# UniStow deployment

Docker Compose runs FastAPI, PostgreSQL 16, Nginx and Eclipse Mosquitto on one
Ubuntu EC2 instance. PostgreSQL uses an internal Docker network. Certbot renews
the public certificate used by Nginx and Mosquitto.

## Server and DNS

The initial deployment on 4 November 2026 uses instance `i-0455c51903253118b`
in `eu-north-1`, Elastic IP `13.61.161.1`, and `/opt/unistow` as the application
directory. The public URL is https://unistow.app; `www` redirects to this address.
Both DNS records use DNS-only mode. Both names share a Let's Encrypt certificate.

The deployed application uses Stripe sandbox payments and communicates with Locker 4.
Keep its device key in the private production environment file.

Use Ubuntu 24.04 LTS, at least 2 GiB RAM and 20 GiB storage. Allow TCP ports 80 and
443 publicly and restrict SSH (22) to authorised source addresses. For MQTT,
allow TCP 8883 from the Pi network's public egress address. Do not expose 5432 or 8000.
Keep the instance metadata service on IMDSv2. Install Docker Engine and the Compose
plugin using Docker's official Ubuntu instructions.

In Cloudflare, point the apex A record (`@`) to the server's public IPv4 address and
add a `www` CNAME pointing to `unistow.app`. Start with DNS-only records so Certbot can
obtain certificates directly. If proxying is enabled later, use Full (strict) TLS.
An automatically assigned EC2 IPv4 address can change after a stop/start; use an
Elastic IP for a stable address, accounting for AWS IPv4 charges.

## Configuration and first start

Copy the project to `/opt/unistow`. Create a private `.env.production` file there
with permissions `600` containing the following variables. Generate a separate,
strong database password. Never commit this file or put secrets in EC2 user data.

```dotenv
POSTGRES_PASSWORD=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
UNISTOW_DEVICE_KEY=
MQTT_APP_PASSWORD=
UNISTOW_OPEN_TEST=1
UNISTOW_MQTT_OPEN=0
```

These flags select delivery-test mode for commissioning. The deployed Locker 4
uses `UNISTOW_OPEN_TEST=0` and `UNISTOW_MQTT_OPEN=1`. Its production environment
also sets `UNISTOW_OVERDUE_BILLING=1` for daily Stripe sandbox charges.
Stripe must use sandbox keys. The device key must match the physical controller.
The webhook signing secret must belong to the deployed endpoint, not Stripe CLI.

Before starting PostgreSQL on a new EC2 host, create its private key and self-signed
certificate on the host. The certificate identifies the Compose service `db`.
FastAPI trusts the mounted public certificate and checks the hostname. Only the
database container receives the private key. PostgreSQL rejects unencrypted TCP
connections and uses the existing cluster rules for authentication over TLS.

```sh
sudo install -d -m 700 /etc/unistow/postgres-tls
sudo sh -ec 'cd /etc/unistow/postgres-tls
  test ! -e server.key && test ! -e server.crt || exit 1
  umask 077
  openssl req -x509 -newkey rsa:3072 -nodes -sha256 -days 365 \
    -subj /CN=db -addext subjectAltName=DNS:db -addext extendedKeyUsage=serverAuth \
    -keyout server.key -out server.crt
  chown 999:999 server.key
  chmod 600 server.key
  chmod 644 server.crt'
```

Renew this database certificate before expiry. Generate a replacement pair in a
separate directory, keep the old pair for rollback, then install the new files and
recreate both `db` and `app` together so their bind mounts use the new pair.

Before starting FastAPI, generate a separate certificate for the internal HTTPS
listener. Nginx verifies the service name `app`. The container health check
verifies the loopback address. Only FastAPI receives the private key.

```sh
sudo install -d -m 700 /etc/unistow/app-tls
sudo sh -ec 'cd /etc/unistow/app-tls
  test ! -e server.key && test ! -e server.crt || exit 1
  umask 077
  openssl req -x509 -newkey rsa:3072 -nodes -sha256 -days 365 \
    -subj /CN=app -addext subjectAltName=DNS:app,IP:127.0.0.1 \
    -addext extendedKeyUsage=serverAuth -keyout server.key -out server.crt
  chown 10001 server.key
  chmod 644 server.crt'
```

Renew the internal FastAPI certificate before expiry. Keep the previous pair for
rollback, install the replacement and recreate both `app` and `nginx` so they
use the same certificate. Certbot renews the public certificate separately.

On a new server, obtain the certificate before starting the production proxy.
Run the following from the application directory with port 80 available.
The temporary Nginx container serves the ACME challenge for both domain names.

```sh
sudo apt-get update && sudo apt-get install -y certbot
sudo mkdir -p /var/www/letsencrypt
sudo docker run -d --name unistow-acme-bootstrap -p 80:80 \
  -v /var/www/letsencrypt:/usr/share/nginx/html:ro nginx:stable-alpine
sudo certbot certonly --webroot -w /var/www/letsencrypt --cert-name unistow.app \
  -d unistow.app -d www.unistow.app
sudo docker rm -f unistow-acme-bootstrap
```

Install the renewal hook and enable the timer. Verify renewal after Nginx starts
with `sudo certbot renew --cert-name unistow.app --dry-run`.

```sh
sudo install -m 755 deploy/reload-nginx /etc/letsencrypt/renewal-hooks/deploy/reload-unistow-nginx
sudo systemctl enable --now certbot.timer
```

Provision the [MQTT broker](#self-hosted-mqtt) before this first Compose start.

```sh
sudo docker compose --env-file .env.production -f compose.production.yaml -p unistow up -d --build
sudo docker compose --env-file .env.production -f compose.production.yaml -p unistow ps
```

On an empty volume, PostgreSQL creates the schema and nine locker records. Only
Locker 4 is enabled. Existing local accounts and rentals are not copied by these
commands. Do not connect the physical controller to two backends simultaneously.

Register `https://unistow.app/api/stripe/webhook` in the Stripe sandbox with events
`checkout.session.completed`, `checkout.session.expired`,
`checkout.session.async_payment_succeeded` and
`checkout.session.async_payment_failed`. Save its signing secret and recreate the
app container. Set the Pi's `server_url` to `https://unistow.app` for HTTPS
heartbeats and collection.

## Checks

Verify HTTPS, registration, sign-in, Secure/HttpOnly session cookies, locker
availability and Stripe sandbox payment confirmation. Check hardware heartbeat,
opening and collection in person before demonstrating physical access.

The app accepts forwarded headers because its port is accessible only within the
private Docker networks. Do not publish the app port directly.

## EC2 inbound access

On 6 November 2026, the EC2 console showed three inbound rules for
`launch-wizard-2`. The group permits public IPv4 traffic on TCP ports 80
and 443 and restricts SSH (TCP port 22) to a single IPv4 address (`/32`).
The group has no inbound rule for PostgreSQL (5432) or FastAPI (8000).

<a href="../docs/images/deployment/unistow-ec2-inbound-rules.png"><img src="../docs/images/deployment/unistow-ec2-inbound-rules.png" alt="EC2 inbound rules showing public HTTP and HTTPS and SSH restricted to one IPv4 address" width="640"></a>

On 10 November the console showed five IPv4 inbound rules. HTTP (80) and
HTTPS (443) were public, and three individual /32 source addresses could use
SSH (22). This screenshot predates the Pi's successful TLS connection on port
8883 later that evening.

<a href="../docs/images/deployment/unistow-ec2-inbound-ports-nov-10.png"><img src="../docs/images/deployment/unistow-ec2-inbound-ports-nov-10.png" alt="Five inbound rules on 10 November, cropped to their types and ports" width="640"></a>

On 27 November, the AWS Console showed six inbound IPv4 rules for the attached
`launch-wizard-2` group: HTTP (80), HTTPS (443) and MQTT/TLS (8883) allowed
`0.0.0.0/0`, while SSH (22) was limited to three individual `/32` addresses.
There were no inbound rules for 5432 or 8000. Outbound traffic was unrestricted.

<a href="../docs/images/deployment/unistow-ec2-inbound-rules-2026-11-27.png"><img src="../docs/images/deployment/unistow-ec2-inbound-rules-2026-11-27.png" alt="Six inbound rules on 27 November showing restricted SSH and public HTTP, HTTPS and MQTT over TLS" width="640"></a>

The MQTT source rule is broader than the setup recommendation above: the broker
is reachable from any IPv4 address, not just the Pi's network. TLS, passwords
and topic ACLs remain required, but IP restriction must not be claimed for
port 8883. The rule was inspected without changing it.

## Storage encryption

On 6 November 2026, the EC2 console showed **Encrypted** for the 20 GiB gp3
root volume attached to `unistow-server` at `/dev/sda1` in `eu-north-1`.
The volume uses the AWS-managed EBS key (`aws/ebs`). This provides encryption
at rest for the PostgreSQL data stored on that disk.

<a href="../docs/images/deployment/unistow-ebs-encryption.png"><img src="../docs/images/deployment/unistow-ebs-encryption.png" alt="EC2 volume encryption details showing Encrypted and the aws/ebs key alias" width="640"></a>

The AWS Console check on 27 November reconfirmed that the attached root volume
was a 20 GiB gp3 volume marked **Encrypted**, with the key alias `aws/ebs`.

<a href="../docs/images/deployment/unistow-ebs-encryption-2026-11-27.png"><img src="../docs/images/deployment/unistow-ebs-encryption-2026-11-27.png" alt="UniStow root volume on 27 November showing its instance attachment, encryption and aws/ebs key alias" width="640"></a>

This evidence covers the EC2 volume only. See the
[device security limitations](../hardware/README.md#device-credentials-and-physical-access)
for credential storage and unverified protection on the Raspberry Pi.

## Architecture check on 27 November 2026

A read-only SSH check of the running EC2 deployment confirmed:

- FastAPI, PostgreSQL, Nginx and Mosquitto were running. The app and database
  containers passed their configured health checks.
- The public website returned HTTP 200 over verified HTTPS. The Nginx
  configuration enables upstream certificate verification; a separate request
  to FastAPI using its trusted certificate also returned HTTP 200.
- An async SQLAlchemy connection used `PGSSLMODE=verify-full`.
  PostgreSQL's `pg_stat_ssl` reported TLS 1.3 for that connection.
- The MQTT certificate passed hostname and trust verification over TLS 1.3.
  The app identity connected successfully; an anonymous connection was rejected.
  Broker and topic ACL files matched the repository configuration.
- Docker published only ports 80, 443 and 8883. The database network was
  internal, with neither PostgreSQL's port 5432 nor FastAPI's port 8000
  published. The production environment file, broker password file and the
  MQTT, app and database private key files all had permissions `600`.
- Instance metadata identified `launch-wizard-2` and rejected a request
  without an IMDSv2 token with HTTP 401.

<a href="../docs/images/deployment/unistow-ec2-instance-summary-2026-11-27.png"><img src="../docs/images/deployment/unistow-ec2-instance-summary-2026-11-27.png" alt="UniStow EC2 instance summary on 27 November showing Running and IMDSv2 Required" width="640"></a>

<a href="../docs/images/deployment/unistow-ec2-containers-2026-11-27.png"><img src="../docs/images/deployment/unistow-ec2-containers-2026-11-27.png" alt="EC2 containers on 27 November showing four running services, app and database health, and published ports" width="640"></a>

<a href="../docs/images/deployment/unistow-postgres-tls-2026-11-27.png"><img src="../docs/images/deployment/unistow-postgres-tls-2026-11-27.png" alt="PostgreSQL TLS evidence on 27 November showing the app&#x27;s verify-full setting and two TLS 1.3 connections" width="640"></a>

<a href="../docs/images/deployment/unistow-https-verification-2026-11-27.png"><img src="../docs/images/deployment/unistow-https-verification-2026-11-27.png" alt="HTTPS checks on 27 November showing HTTP 200 and successful certificate verification for the public website and internal FastAPI endpoint" width="640"></a>

<a href="../docs/images/deployment/unistow-mqtt-tls-2026-11-27.png"><img src="../docs/images/deployment/unistow-mqtt-tls-2026-11-27.png" alt="MQTT TLS check on 27 November showing TLS 1.3 and successful certificate and hostname verification for unistow.app on port 8883" width="640"></a>

<a href="../docs/images/deployment/unistow-mqtt-authentication-2026-11-27.png"><img src="../docs/images/deployment/unistow-mqtt-authentication-2026-11-27.png" alt="MQTT authentication check on 27 November showing successful app login and rejection of an anonymous connection" width="546"></a>

<a href="../docs/images/deployment/unistow-mqtt-access-rules-2026-11-27.png"><img src="../docs/images/deployment/unistow-mqtt-access-rules-2026-11-27.png" alt="MQTT broker configuration and topic access rules on 27 November showing anonymous access disabled and separate command and event permissions for the app and device" width="640"></a>

Compared with repository commit `c950b85`, 17 of the 22 backend Python files
matched byte for byte. The other five differed only in whitespace and line
wrapping; their parsed Python syntax trees were identical. The production
Compose file, Nginx configuration, broker configuration, topic ACL and
PostgreSQL TLS access rules also matched byte for byte. Physical MQTT opening
and overdue billing were enabled; delivery-test mode was disabled, and the
Stripe key was a sandbox key.

The AWS Console check confirmed the [current network rules](#ec2-inbound-access)
and [EBS encryption](#storage-encryption). The author also supplied
[Pi service, file permission, storage and network evidence](../hardware/README.md#device-check-on-27-november-2026).
The Pi's running unit uses the system Python interpreter rather than the virtual
environment in the supplied unit. Its configuration file specifies the production
HTTPS address and physical MQTT mode, and its controller process had an established
TCP connection to the broker on port 8883. Successful heartbeat requests and a
database update 1.8 seconds before the check confirmed fresh device API activity.
An authenticated TLS subscriber also received two fresh MQTT door-state readings
from the controller, as shown in the linked Pi evidence.
These checks did not exercise the physical locker or make a payment.

## Backups and updates

Before an update, take a database backup and copy it to a separate secure location:

```sh
umask 077
sudo docker compose --env-file .env.production -f compose.production.yaml -p unistow exec -T db pg_dump -U unistow -d unistow -Fc > unistow-backup.dump
```

Test restoration into a separate database. The PostgreSQL volume survives container
recreation, but it is not a backup and does not protect against disk loss.
Never use `docker compose down -v` on this deployment.

After updating the source, rerun the build/start command. Database schema changes
require explicit SQL updates; initialisation scripts run only on an empty volume.
The repository contains the current schema and locker seed. Historical upgrade
scripts remain available in Git history. Back up and compare an existing database
with the current schema before preparing an update.

### Unpaid-balance rollout on 22 November 2026

EC2 was updated from merged commit `5243267` with the local changes on
`master`: clearer balance styling, unavailable booking cards and test updates.
At deployment time, those additional changes had not yet been pushed to GitHub.
The release manifest at
`/opt/unistow/release-issue19.json` records the source archive checksum and
deployed image.

The previous application image and source were retained under
`/var/backups/unistow/issue19-20261122T023222`. A private database backup was
copied off the server and successfully restored into a separate local database;
that temporary database was removed after verification. A second snapshot was
taken after stopping the app for the update. Migration
`005_booking_balance_review.sql` was then applied to the existing database.

Only the app container was recreated, followed by an Nginx configuration check
and reload. PostgreSQL and Mosquitto continued running. The app became healthy
and the public HTTPS endpoint returned 200. Live checks confirmed that the
synthetic Locker 5 debt rejects a new Locker 4 reservation with HTTP 409 without
creating a rental. See
the [test record](../docs/usability-testing.md#ec2-check-debt-on-locker-5-blocks-a-new-locker-4-rental)
for the fixture, screenshots and verification limits.

References: [Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/),
[Certbot renewal](https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates), and
[Stripe webhooks](https://docs.stripe.com/webhooks).

### Checkout recovery rollout on 28 November 2026

Commit `7f15c09bf11e0407d61615be2ed03365ef24be4f`, including the checkout
recovery and rental cutoff fixes from `d259adf`, was deployed at 00:52 UTC.
The [release record](../docs/evidence/deployment-2026-11-28.json) identifies
the source archive, running image, rollback image and verification results.
The same manifest is stored at `/opt/unistow/release-7f15c09.json`.

A PostgreSQL backup was copied to a private off-server directory and restored
successfully into an isolated local database, which was then removed. The
server retains the backup and previous source under
`/var/backups/unistow/checkout-7f15c09-20261128`, with the previous image tagged
`unistow-app:rollback-7f15c09`.

Only the application container was recreated. Nginx passed its configuration
check and was reloaded; PostgreSQL and Mosquitto continued running. The database
schema, dependencies and production configuration were unchanged. All 75
runtime source files matched the release, and the app became healthy without
startup errors. The home page, sign-in page and locker API returned HTTP 200;
the three updated JavaScript files matched the committed bytes. Anonymous
requests to both checkout endpoints returned HTTP 401.

A read-only check from the application confirmed PostgreSQL TLS with
`verify-full`, an established MQTT connection and unchanged rental and payment
counts. Four cutoff calculations passed inside the deployed image. These
checks did not create a Stripe payment or send a door command. Locker 4's
heartbeat was already stale before deployment, and the public API correctly
reported it offline. A physical check requires the controller to reconnect.

## Self-hosted MQTT

The Compose service `mosquitto` runs Eclipse Mosquitto on EC2. Both the Pi and
FastAPI verify the TLS certificate for `unistow.app:8883`. A network alias
lets FastAPI reach the broker directly on the Compose network. The broker mounts
a copy of the domain certificate and key, and its own hashed password file. The ACL grants the app write
access to commands and read access to events. The device has the reverse grants.
The broker disables anonymous access, retained messages and persistent storage.
The clients use clean sessions and QoS 0. Expired or uncertain opening commands
are never retried automatically.

After obtaining the public certificate and before running the updated production
Compose file, provision two different MQTT passwords using the prompts below.
Run the `-c` command only for a new password file. To rotate an existing user,
omit `-c`, update its client and reload the broker.

```sh
sudo install -d -o 1883 -g 1883 -m 700 /etc/unistow/mqtt
sudo install -o 1883 -g 1883 -m 600 /etc/letsencrypt/live/unistow.app/privkey.pem /etc/unistow/mqtt/server.key
sudo install -o 1883 -g 1883 -m 644 /etc/letsencrypt/live/unistow.app/fullchain.pem /etc/unistow/mqtt/server.crt
sudo docker run --rm -it --user 1883:1883 -v /etc/unistow/mqtt:/keys --entrypoint mosquitto_passwd eclipse-mosquitto:2 -c /keys/passwords unistow-app
sudo docker run --rm -it --user 1883:1883 -v /etc/unistow/mqtt:/keys --entrypoint mosquitto_passwd eclipse-mosquitto:2 /keys/passwords unistow-locker-4
```

Save the app password as `MQTT_APP_PASSWORD` in the private `.env.production`.
Put the device password on the Pi using
the [controller instructions](../hardware/README.md#connect-locker-4-to-mosquitto).
Install the Certbot renewal hook above so both services pick up renewed
certificates. Allow TCP 8883 from the Pi's network before the Pi test.

Start in delivery-test mode with `UNISTOW_OPEN_TEST=1` and `UNISTOW_MQTT_OPEN=0`.
Bring up the production Compose stack, verify the broker logs and run **Test open
delivery** with the Pi configured for test mode. Then set
`UNISTOW_OPEN_TEST=0` and `UNISTOW_MQTT_OPEN=1`, recreate the app, and set the
Pi to physical mode. Check the empty-locker opening and collection cycle.
The Pi uses HTTPS for heartbeats and collection in both MQTT modes.

### EC2 deployment on 10 November 2026

Docker Compose started `mosquitto` alongside the running `app`, `db` and
`nginx` services. The broker uses the certificate for `unistow.app` and the
renewal hook refreshes its copy. Two test clients on the EC2 Docker network
verified the certificate and exchanged a test command and a matching
acknowledgement using the app and device identities. The broker rejected
anonymous access. The public website returned HTTP 200 after the rollout.

The Pi then connected to `unistow.app:8883` from its own network and verified
the TLS certificate. The app's delivery test received a matching acknowledgement
from the Pi without actuating the latch. After the controller service restarted in
physical mode, EC2 received a fresh `open` reading with `ready=true`. The live
FastAPI container connected as `unistow-app` with `UNISTOW_MQTT_OPEN=1`, and
the public site returned HTTP 200. After the prototype wiring was corrected, the
broker received `closed` and PostgreSQL recorded rental 45 as completed at
22:45 Dublin time. That check did not demonstrate ordinary website opening during
an active paid rental. The later
[27 November check](../docs/usability-testing.md#27-november-2026--correlated-mqtt-and-collection-check-65)
records a physical rental cycle with correlated MQTT messages.

EC2 instance metadata identified `launch-wizard-2` as the attached security
group. If the Pi moves to a different network, check that this group allows
TCP 8883 from the new network's public egress address.

### Local broker check

Local Compose publishes MQTT on loopback. Create the local secrets directory
once and use two development passwords. The certificate identifies localhost.
The production setup above uses the public domain certificate instead.

```sh
mkdir -m 700 .local-mqtt
openssl req -x509 -newkey rsa:2048 -nodes -sha256 -days 30 -subj /CN=localhost \
  -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1' \
  -keyout .local-mqtt/server.key -out .local-mqtt/server.crt
docker run --rm -it -v "$PWD/.local-mqtt:/keys" --entrypoint mosquitto_passwd eclipse-mosquitto:2 -c /keys/passwords unistow-app
docker run --rm -it -v "$PWD/.local-mqtt:/keys" --entrypoint mosquitto_passwd eclipse-mosquitto:2 /keys/passwords unistow-locker-4
docker run --rm -v "$PWD/.local-mqtt:/keys" --entrypoint sh eclipse-mosquitto:2 -ec 'chown -R 1883:1883 /keys && chmod 600 /keys/server.key /keys/passwords'
docker compose up -d mosquitto
```

Set `MQTT_HOST=localhost`, `MQTT_APP_PASSWORD` and the absolute path to the
public certificate in `MQTT_CA_FILE` for the local backend. Select delivery-test
or physical mode as above. The local TLS test on 10 November used the actual
server and Pi MQTT code, with simulated GPIO. It received telemetry, acknowledged
the test command without movement and acknowledged a simulated physical opening.
The broker rejected anonymous and invalid logins and blocked each client's
attempt to publish to the other client's topic.

## Daily overdue test billing

Follow the [worker configuration and billing rules](../docs/database.md#daily-test-billing).
For production, set the flag in `.env.production` and recreate the app container.
The [rental 45 record](../docs/usability-testing.md#after-the-automatic-billing-deadline--rental-45)
documents the deadline check; use Stripe sandbox keys for commissioning.

## Outstanding payment recovery

Before deploying Pay outstanding against an older database, back it up and ensure
its structure includes `overdue_payments` as defined in `database/schema.sql`.
New installations create this table automatically.

The signed Stripe Checkout webhook also handles outstanding payments. Verify a
failed test charge through Checkout, confirm its balance clears after Stripe
confirmation and check that Finish rental stays available. A browser return URL
alone must never mark the charge paid.
