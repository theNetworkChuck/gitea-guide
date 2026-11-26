# 2. Install Gitea

**Video:** 3:48 to 8:41
**What you'll do:** install Docker, set up Gitea with its official Docker Compose file plus one small file of our own, get an HTTPS certificate from Let's Encrypt, and finish Gitea's setup page.

Everything in this chapter runs **on the server**, logged in as root.

New to Docker and Docker Compose? You don't need to know them for this, but if you want to: Docker runs apps in containers, and Docker Compose starts several containers from one file. Here it's two: Gitea and a PostgreSQL database.

## Step 1: Install Docker

These are adapted from Docker's steps for Ubuntu ([docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/)); their page has the newest version. First, add Docker's package repository:

```bash
apt-get update && apt-get install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list
```

Then install Docker and Docker Compose:

```bash
apt-get update && apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Check it:

```bash
docker compose version
```

## Step 2: Make a folder for Gitea

```bash
mkdir gitea
cd gitea
```

Everything Gitea keeps (your repos, its database) will live in this folder.

## Step 3: Make a database password and the `.env` file

Generate a random password:

```bash
openssl rand -hex 24
```

Copy what it prints. Now make a file named `.env` (the dot makes it hidden). It holds the settings the compose files read:

```bash
nano .env
```

```
DB_PASSWORD=paste-the-password-you-just-made
GITEA_DOMAIN=YOUR-SERVER
ACME_EMAIL=you@example.com
```

- **`DB_PASSWORD`**: the password you just made.
- **`GITEA_DOMAIN`**: your server's address from [chapter 1](01-get-a-server.md), like `srv1234567.hstgr.cloud`. No `https://`, no slash.
- **`ACME_EMAIL`**: your email. Gitea registers it with Let's Encrypt when it asks for your certificate.

Save and exit nano: **Ctrl+X**, then **Y**, then **Enter**.

There's a copy of this file in [`examples/.env.example`](../examples/.env.example).

## Step 4: Paste in Gitea's compose file, untouched

```bash
nano docker-compose.yml
```

Open Gitea's docs at [docs.gitea.com/installation/install-with-docker](https://docs.gitea.com/installation/install-with-docker/#postgresql-database), find the **PostgreSQL database** example, copy the whole thing, and paste it in. Don't change anything. Save and exit.

Check it's there:

```bash
ls
```

> [!NOTE]
> Why not edit their file? Because our changes go in a second file (next step), and Docker Compose lays it on top by itself. Their file stays exactly as the docs have it, so when Gitea updates the example, you can see what changed.

## Step 5: Add our changes in an override file

Docker Compose automatically reads a file named `docker-compose.override.yml` next to `docker-compose.yml` and applies it on top.

```bash
nano docker-compose.override.yml
```

Paste this (it's also in [`examples/docker-compose.override.yml`](../examples/docker-compose.override.yml)):

```yaml
services:
  server:
    environment:
      - GITEA__database__PASSWD=${DB_PASSWORD}
      - GITEA__server__DOMAIN=${GITEA_DOMAIN}
      - GITEA__server__ROOT_URL=https://${GITEA_DOMAIN}/
      - GITEA__server__PROTOCOL=https
      - GITEA__server__ENABLE_ACME=true
      - GITEA__server__ACME_ACCEPTTOS=true
      - GITEA__server__ACME_DIRECTORY=/data/gitea/https
      - GITEA__server__ACME_EMAIL=${ACME_EMAIL}
      - GITEA__server__REDIRECT_OTHER_PORT=true
      - GITEA__server__PORT_TO_REDIRECT=3080
      - GITEA__server__SSH_DOMAIN=${GITEA_DOMAIN}
      - GITEA__server__SSH_PORT=222
    ports: !override
      - "443:3000"
      - "80:3080"
      - "222:22"
  db:
    environment:
      - POSTGRES_PASSWORD=${DB_PASSWORD}
```

Save and exit. What it changes:

| Line(s) | What it does |
|---------|--------------|
| `PASSWD`, `POSTGRES_PASSWORD` | Gitea and the database both use your password from `.env` instead of the docs' `gitea` |
| `DOMAIN`, `ROOT_URL` | Gitea knows its own address, so its links are right |
| `PROTOCOL`, `ENABLE_ACME`, `ACME_*` | Gitea gets its own HTTPS certificate from Let's Encrypt. No nginx, no Caddy |
| `ACME_DIRECTORY` | Keeps the certificate in Gitea's data folder. Without it, every time the container is recreated it asks Let's Encrypt for a new one and you hit their limit of 5 a week |
| `REDIRECT_OTHER_PORT`, `PORT_TO_REDIRECT` | Anyone who visits `http://` gets sent to `https://` |
| `SSH_DOMAIN`, `SSH_PORT=222` | Clone links show port 222. Port 22 is the server's own SSH; Gitea's Git-over-SSH is 222 |
| `ports: !override` | Replaces the docs' port list: the website moves from 3000 to 443 (and 80), SSH stays on 222. Port 3000 is no longer open to the internet |

Check that the two files merge the way you expect:

```bash
docker compose config
```

You should see `published: "443"`, `"80"` and `"222"` under ports, and your password (not `gitea`) in both password lines.

## Step 6: Start it

```bash
docker compose up -d
```

`-d` runs it in the background. Docker pulls the Gitea and PostgreSQL images and starts both. Watch Gitea come up and get its certificate:

```bash
docker compose logs -f server
```

Look for lines about ACME and the certificate. In our tests it took about 4 seconds. Press **Ctrl+C** to stop watching (Gitea keeps running).

## Step 7: Finish the setup page right away

Open **`https://YOUR-SERVER`** in your browser. The lock icon should be there, and you land on **Initial Configuration**.

> [!WARNING]
> Until you click Install, this page is open to anyone who finds it, and your database password is filled in on it. Do this step right after `docker compose up`.

Most of it is already filled in from your files. Check:

| Field | Should be |
|-------|-----------|
| Database Type | PostgreSQL |
| Host | `db:5432` |
| Server Domain | `YOUR-SERVER` |
| SSH Server Port | `222` |
| Gitea Website URL | `https://YOUR-SERVER/` |

Then scroll down to **Optional Settings**:

1. Open **Server and Third-Party Service Settings** and tick **Only administrators can create user accounts (no self-registration)**. It's **unticked by default**. Leave it and anyone on the internet can make an account on your server.
2. Same section: tick **Require sign-in to view pages**. Now strangers can't see anything, not even which Gitea version you run.
3. Open **Administrator Account Settings** and make your admin account (your username, email, a strong password). With sign-ups off, this is the easy way to get your account.

Click **Install Gitea**. A few seconds later you're on your own self-hosted GitHub.

**Proof the lock is on:** open a private browser window, go to `https://YOUR-SERVER/user/sign_up`. It should say registration is disabled.

## Home lab version (no HTTPS)

Let's Encrypt can only give a certificate to a server it can reach from the internet. If your server is at home and not exposed, use this override instead (it's [`examples/docker-compose.override.homelab.yml`](../examples/docker-compose.override.homelab.yml)):

```yaml
services:
  server:
    environment:
      - GITEA__database__PASSWD=${DB_PASSWORD}
      - GITEA__server__DOMAIN=${GITEA_DOMAIN}
      - GITEA__server__ROOT_URL=http://${GITEA_DOMAIN}:3000/
      - GITEA__server__SSH_DOMAIN=${GITEA_DOMAIN}
      - GITEA__server__SSH_PORT=222
  db:
    environment:
      - POSTGRES_PASSWORD=${DB_PASSWORD}
```

- In `.env`, `GITEA_DOMAIN` is your server's IP, like `192.168.4.3`. `ACME_EMAIL` isn't needed.
- The docs' ports stay as they are (3000 for the website, 222 for SSH).
- Browse to **`http://YOUR-SERVER-IP:3000`** and do Step 7 the same way.

We ran this version on Gitea 28.4.0: the setup page came up on port 3000 with the database, port 222 and the `http://...:3000/` URL already filled in.

**Next:** [3. Use it yourself](03-use-it-yourself.md)
