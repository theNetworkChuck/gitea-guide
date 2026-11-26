# Cheat sheet

Every command from the video, in order. Swap in **`YOUR-SERVER`**, **`YOUR-USERNAME`** and your tokens.

## On the server: install

| Do this | Command |
|---------|---------|
| Log in | `ssh root@YOUR-SERVER` |
| Install Docker (add the repo first, [chapter 2](02-install-gitea.md#step-1-install-docker)) | `apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` |
| Make the folder | `mkdir gitea && cd gitea` |
| Make a database password | `openssl rand -hex 24` |
| Settings file | `nano .env` ([example](../examples/.env.example)) |
| Gitea's compose file, untouched | `nano docker-compose.yml` (paste the PostgreSQL example from [the docs](https://docs.gitea.com/installation/install-with-docker/#postgresql-database)) |
| Our changes | `nano docker-compose.override.yml` ([example](../examples/docker-compose.override.yml)) |
| Check the merged config | `docker compose config` |
| Start it | `docker compose up -d` |
| Watch it | `docker compose logs -f server` |
| Then | Open `https://YOUR-SERVER`, tick **Only administrators can create user accounts** and **Require sign-in to view pages**, make your admin, **Install Gitea** |

## On your computer: push your code

| Do this | Command |
|---------|---------|
| Make an SSH key (skip if you have one) | `ssh-keygen -t ed25519` |
| Print it to paste into Gitea | `cat ~/.ssh/id_ed25519.pub` |
| Sign Gitea's verify token | `echo -n 'TOKEN' \| ssh-keygen -Y sign -n gitea -f ~/.ssh/id_ed25519` |
| Check Gitea knows you | `ssh -T -p 222 git@YOUR-SERVER` |
| See your remotes | `git remote -v` |
| Grab anything only on GitHub | `git pull` |
| Move GitHub out of the way | `git remote rename origin github` |
| Make Gitea the main remote | `git remote add origin ssh://git@YOUR-SERVER:222/YOUR-USERNAME/git-good.git` |
| Push | `git push -u origin main` |

## Your AI agent

| Do this | Command |
|---------|---------|
| Download the Gitea MCP server (Mac, Apple silicon) | `curl -LO https://gitea.com/gitea/gitea-mcp/releases/download/v1.13.0/gitea-mcp_Darwin_arm64.tar.gz` |
| Unpack it | `tar -xzf gitea-mcp_Darwin_arm64.tar.gz` |
| Add it to Claude Code | `claude mcp add gitea -e GITEA_HOST=https://YOUR-SERVER -e GITEA_ACCESS_TOKEN=THE-BOTS-TOKEN -- ~/Downloads/gitea-mcp` |
| Check it connected | `claude mcp list` |
| Get a local model | `ollama pull gemma4:31b` |
| Claude Code on the local model | `ollama launch claude --model gemma4:31b` |
| Back to main after the agent's work | `git checkout main && git pull` |
| Bring GitHub-only work into Gitea (mirror) | `git pull github main && git push` |

## On the server: lock it down

| Do this | Command |
|---------|---------|
| Copy your key to the server (Mac, Linux) | `ssh-copy-id root@YOUR-SERVER` |
| Copy your key to the server (Windows PowerShell) | `type $env:USERPROFILE\.ssh\id_ed25519.pub \| ssh root@YOUR-SERVER "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` |
| Lockdown file | `nano /etc/ssh/sshd_config.d/00-lockdown.conf` with `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin prohibit-password` |
| Check and apply | `sshd -t && systemctl reload ssh` |
| Prove passwords are off | `ssh -o PubkeyAuthentication=no root@YOUR-SERVER` |
| Rate-limit SSH | `ufw limit 22/tcp` |
| Allow Gitea | `ufw allow 80,443,222/tcp` |
| Turn on the firewall | `ufw enable` |
| Check it | `ufw status` |
| Back up the database | `docker compose exec -T db pg_dump -U gitea gitea > backup-db.sql` |
| Back up repos and settings | `docker compose stop server && tar czf backup-gitea.tgz gitea && docker compose start server` |
| Update (after changing the version) | `docker compose pull && docker compose up -d` |
