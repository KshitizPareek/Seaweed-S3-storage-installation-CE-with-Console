# SeaweedFS with Admin UI: Docker Compose Install

Single-host deployment of SeaweedFS Community Edition (master, volume, filer, S3, admin UI) using Docker Compose.

## 1. Prerequisites

```bash
sudo systemctl enable --now docker
docker compose version
```

Free ports on the host: 9333, 8080, 8888, 8333, 23646.

```bash
ss -tlnp | grep -E '9333|8080|8888|8333|23646'   # must be empty
```

If a native `weed` install is running, stop it first:

```bash
sudo systemctl disable --now seaweedfs seaweedfs-admin
pkill weed
```

## 2. Project directory

```bash
mkdir -p ~/seaweedfs/{master,vol,filer,admin}
cd ~/seaweedfs
```

## 3. Credentials

```bash
cat > .env <<'EOF'
ADMIN_USER=admin
ADMIN_PASSWORD=ChangeMe123
EOF
chmod 600 .env
```

Set a strong password before exposing the UI.

## 4. docker-compose.yml

```yaml
services:
  master:
    image: chrislusf/seaweedfs
    command: master -ip=master -mdir=/data -volumeSizeLimitMB=1024
    ports: ["9333:9333"]
    volumes: ["./master:/data"]
    restart: unless-stopped

  volume:
    image: chrislusf/seaweedfs
    command: volume -mserver=master:9333 -port=8080 -ip=volume -dir=/data
    ports: ["8080:8080"]
    volumes: ["./vol:/data"]
    depends_on: [master]
    restart: unless-stopped

  filer:
    image: chrislusf/seaweedfs
    command: filer -master=master:9333 -s3 -defaultStoreDir=/data
    ports: ["8888:8888", "8333:8333"]
    volumes: ["./filer:/data"]
    depends_on: [master, volume]
    restart: unless-stopped

  admin:
    image: chrislusf/seaweedfs
    command: admin -port=23646 -masters=master:9333 -dataDir=/data -adminUser=${ADMIN_USER} -adminPassword=${ADMIN_PASSWORD}
    ports: ["23646:23646"]
    volumes: ["./admin:/data"]
    depends_on: [master]
    restart: unless-stopped
```

Any file name works with `-f`, but `docker-compose.yml` or `compose.yaml` is picked up automatically.

## 5. Start

```bash
docker compose up -d
docker compose ps
docker compose logs -f --tail=50
```

## 6. Open firewall (AWS Security Group)

Inbound TCP rules, source restricted to your IP:

| Port | Purpose |
|---|---|
| 23646 | Admin UI |
| 9333 | Master UI |
| 8888 | Filer UI |
| 8333 | S3 API |
| 8080 | Volume server (direct uploads) |

Host firewall (if firewalld is used):

```bash
sudo firewall-cmd --permanent --add-port={9333,8080,8888,8333,23646}/tcp
sudo firewall-cmd --reload
```

## 7. Access the console

| Component | URL |
|---|---|
| Admin UI | `http://<server-ip>:23646` |
| Master | `http://<server-ip>:9333` |
| Filer | `http://<server-ip>:8888` |
| S3 endpoint | `http://<server-ip>:8333` |

Admin login: values from `.env` (default `admin` / `ChangeMe123`).

Local check:

```bash
curl -I http://localhost:23646
```

Without opening ports, use an SSH tunnel:

```bash
ssh -L 23646:localhost:23646 user@<public-ip>
# browse http://localhost:23646
```

## 8. Quick S3 test

Create an access key in the Admin UI (Object Store, Users), then:

```bash
export AWS_ACCESS_KEY_ID=<key>
export AWS_SECRET_ACCESS_KEY=<secret>
aws --endpoint-url http://localhost:8333 s3 mb s3://test
echo hello > hello.txt
aws --endpoint-url http://localhost:8333 s3 cp hello.txt s3://test/
aws --endpoint-url http://localhost:8333 s3 ls s3://test/
```

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `failed to bind host port 0.0.0.0:9333: address already in use` | Find the owner with `ss -tlnp \| grep 9333`, stop it, or remap, e.g. `"19333:9333"`. Then `docker compose down && docker compose up -d`. |
| Admin container exits | `docker compose logs admin`; run `docker run --rm chrislusf/seaweedfs admin -h` to confirm your image supports `weed admin`. |
| Containers start but UI unreachable | Security Group or firewall missing the port. |
| Data lost after recreate | Confirm the `./master`, `./vol`, `./filer`, `./admin` bind mounts exist. |

## 10. Operations

```bash
docker compose pull && docker compose up -d   # upgrade
docker compose restart admin                   # restart one service
docker compose down                            # stop (data stays in ./ dirs)
```

## 11. Production notes

- Run 3 masters and multiple volume servers on separate hosts.
- Put the admin UI and S3 endpoint behind TLS (nginx or HAProxy).
- Pin the image tag instead of using `latest`.
- Never expose 9333, 8080 or 23646 to the public internet.
