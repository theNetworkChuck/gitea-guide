# 7. Lock it down

**Video:** 21:33 to 24:20
**What you'll do:** stop password logins to your server, add a firewall, and turn on two-factor authentication for your Gitea account. Plus backups and updates, which aren't in the video.

Your server is on the internet. Right now anyone can try to log in as root with a password, over and over. Gitea itself is fine (sign-ups are off and sign-in is required), so the weak spot is the server's own SSH. Three quick fixes.

Home lab, not exposed to the internet? These matter less, but they're good practice. **Don't skip the 2FA.**

## 1. SSH keys only

### Put your key on the server

You made an SSH key in [chapter 3](03-use-it-yourself.md). Copy it to the server. It asks for the root password one last time.

**Mac and Linux** (what the video uses):

```bash
ssh-copy-id root@YOUR-SERVER
```

**Windows PowerShell** (there's no `ssh-copy-id`):

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@YOUR-SERVER "mkdir -p ~/.ssh && tee -a ~/.ssh/authorized_keys"
```

Now log in again. It should **not** ask for a password:

```bash
ssh root@YOUR-SERVER
```

> [!CAUTION]
> If it still asks for a password, stop here and fix the key first. The next step turns passwords off, and without a working key you lock yourself out. Have more than one key? `ssh-copy-id -i ~/.ssh/id_ed25519.pub root@YOUR-SERVER` sends the right one.

Home lab, where you log in as your own user instead of root? Use `ssh-copy-id YOUR-USER@YOUR-SERVER-IP`.

### Turn off password logins

On the server, make a lockdown file:

```bash
nano /etc/ssh/sshd_config.d/00-lockdown.conf
```

Paste these three lines:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```

Save and exit (**Ctrl+X**, **Y**, **Enter**). What they do: no password logins, no keyboard-interactive logins (another way to type a password), and root can log in **only** with a key.

> [!IMPORTANT]
> The file name has to start with **`00-`**. SSH uses the first value it finds for each setting, and many cloud images ship a `50-cloud-init.conf` that turns passwords back **on**. `00-` sorts first, so yours wins.

Check the file for mistakes, then reload SSH:

```bash
sshd -t && systemctl reload ssh
```

`sshd -t` prints nothing when everything's fine.

**Prove it.** Keep your current session open. From your computer, in a **new** terminal, try to log in with a password only:

```bash
ssh -o PubkeyAuthentication=no root@YOUR-SERVER
```

You should get `Permission denied (publickey)` with no password prompt. (In the video, Chuck tries from a Windows PC with no key on it: denied.)

## 2. A firewall

Ubuntu's built-in firewall is `ufw`. It works the same on Hostinger, any other cloud, or a box in your closet. On the server:

Rate-limit SSH, so bots can't hammer port 22:

```bash
ufw limit 22/tcp
```

`limit` still lets you in from anywhere (so a home IP that changes is no problem). It blocks any address that connects 6 or more times in 30 seconds, which is what password-guessing bots do.

Allow Gitea's ports (web, HTTPS, Git over SSH):

```bash
ufw allow 80,443,222/tcp
```

Turn it on. It warns that it may cut SSH connections; type `y`. You stay connected because port 22 is allowed.

```bash
ufw enable
```

Check:

```bash
ufw status
```

You should see `22/tcp LIMIT Anywhere`, and `80,443,222/tcp ALLOW Anywhere`. Then, in a **new** terminal on your computer, `ssh root@YOUR-SERVER` should still log you in.

> [!WARNING]
> **ufw does not cover ports Docker opens.** Docker writes its own firewall rules and goes around ufw. That's fine here, because 80, 443 and 222 are meant to be public. But any port you publish in a compose file later is open to the whole internet, even if `ufw status` says otherwise. We tested it: a container on port 8099 with no ufw rule was reachable from four countries. Only publish ports you want public. (That's one reason the override file in chapter 2 removes Gitea's port 3000.)

**Have a static IP?** You can lock port 22 to only you. Run this on the server, from the computer you'll always SSH from. First check what the server sees as your address:

```bash
echo "${SSH_CLIENT%% *}"
```

It must print **your public IPv4 address** (four numbers with dots). If it's empty, or has colons in it (that's IPv6, and home IPv6 addresses change), stop here and keep the `limit` rule. If it's right:

```bash
[ -n "$SSH_CLIENT" ] && ufw allow from ${SSH_CLIENT%% *} to any port 22 proto tcp && ufw delete limit 22/tcp
```

Before you close this session, open a **new** terminal and `ssh root@YOUR-SERVER`. If it hangs, go back to the old session and run `ufw limit 22/tcp` to undo.

Home lab version: `ufw allow from 192.168.1.0/24 to any port 22 proto tcp` (your home network).

If your host has a firewall in its control panel (Hostinger does), you can use it instead or as well. It sits in front of the server, so it covers Docker's ports too.

## 3. Two-factor authentication on Gitea

1. In Gitea, click your avatar (top right), then **Settings**.
2. **Security** tab, then **Enroll in Two-Factor Authentication**.
3. Scan the QR code with your authenticator app, type the 6-digit code, and submit.
4. Gitea shows a **single-use recovery key**. Save it somewhere safe. It's how you get in if you lose your phone.

**Prove it:** sign out and sign back in. It asks for your code. While you're in Security, you can add a **passkey** too.

What 2FA does and doesn't change:

| Thing | After 2FA |
|-------|-----------|
| Signing in on the website | Needs your code |
| `git push` over SSH | Still works (your key) |
| Your AI agent | Still works (its own token) |
| `git push` over HTTPS with your password | **Stops working.** Use SSH, or an access token instead of your password |

## Bonus: backups and updates (not in the video)

Everything Gitea has lives in your `~/gitea` folder: the database in `postgres/`, your repos and settings in `gitea/`. Back up both.

```bash
cd ~/gitea
docker compose exec -T db pg_dump -U gitea gitea > backup-db.sql
docker compose stop server; tar czf backup-gitea.tgz gitea; docker compose start server
```

Copy those two files off the server. (A Hostinger VPS snapshot also works.) Never lose `gitea/gitea/conf/app.ini`: it holds Gitea's secret key.

To update: back up first, change the version number on the `image: docker.gitea.com/gitea:...` line in `docker-compose.yml` to the newest one on [Gitea's releases page](https://github.com/go-gitea/gitea/releases), then run the two commands below.

> [!WARNING]
> Only change the **Gitea** version. Never change the `postgres:18` line on a running install, even if Gitea's docs example moves to a newer Postgres: a new major version of Postgres can't read the old data folder without a dump and restore.

```bash
docker compose pull
docker compose up -d
```

Your certificate is kept (that's the `ACME_DIRECTORY` line in chapter 2), so updates don't ask Let's Encrypt for a new one.

## You did it

Your own GitHub, on a server you control, with your code on it, your agents working issues on it, GitHub as a mirror, and the doors locked. Got it running? Tell Chuck in the comments how it's going.

**Stuck?** [8. Troubleshooting](08-troubleshooting.md)
