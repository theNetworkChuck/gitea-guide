# 8. Troubleshooting

The problems hit while filming come first, then the ones people hit most often.

| You see | Why | Fix |
|---------|-----|-----|
| The agent pushed its branch but **can't open the pull request** | The bot account isn't a collaborator on the repo. Happened in the video | Repo **Settings** → **Collaborators** → add the bot with **Write** ([chapter 4, step 3](04-connect-your-agent.md#step-3-give-the-agent-your-repo)) |
| Gitea won't create the bot account | Usually the email: every account needs a different one. Happened in the video | Use another address |
| Gitea's **Verify** key command fails | Its command ends with a placeholder path (`/path_to_PrivateKey_or_RelatedPublicKey`). Happened in the video | Replace it with `~/.ssh/id_ed25519` ([chapter 3](03-use-it-yourself.md#verify-the-key-optional)) |
| `ssh-copy-id` sent the wrong key, and the server still asks for a password | You have more than one key | `ssh-copy-id -i ~/.ssh/id_ed25519.pub root@YOUR-SERVER` |
| The local model takes forever | It reads every Gitea tool's description on each step | Add `-S issue,pull_request` to the MCP line ([chapter 5](05-local-ai.md#if-its-crawling)) |
| The local agent says it opened a PR, but there isn't one | Smaller models sometimes skip the tools and make it up | Check **Pull Requests** in Gitea. Use a bigger model (the video's is `gemma4:31b`) |
| The browser says the site isn't secure, or the logs show certificate errors | Let's Encrypt couldn't reach your server on port 443, or `GITEA_DOMAIN` doesn't point at it | Check `.env`, check nothing else is on 80/443, then `docker compose logs server` |
| Let's Encrypt says **too many certificates** | Each new container asked for a new certificate | Make sure the `ACME_DIRECTORY=/data/gitea/https` line is in your override. The limit resets after a week |
| Home lab: the site never loads over HTTPS | Let's Encrypt can't give a certificate to a server that isn't on the internet | Use the [home lab override](02-install-gitea.md#home-lab-version-no-https) and `http://YOUR-SERVER-IP:3000` |
| `ssh -T -p 222 git@YOUR-SERVER` says **Permission denied (publickey)** | Gitea doesn't have your key, or you're using a different one | Add `~/.ssh/id_ed25519.pub` in Gitea under **Settings** → **SSH / GPG Keys** |
| `ssh -T` hangs or times out | The Gitea container isn't running, your host's panel firewall blocks 222, or you left off `-p 222` | On the server, `docker compose ps` (both containers Up?). Check the panel firewall. Check the command has `-p 222` |
| `error: src refspec main does not match any` | Your branch is called `master`, not `main` | `git branch -M main`, then push again |
| The mirror fails with **refusing to allow a Personal Access Token to create or update workflow** | Your repo has GitHub Actions files (`.github/workflows/`) and the token can't touch them | Tick **workflow** on the classic token too, and update the mirror's password |
| Clone links show port 22 or `localhost` | The setup page or override didn't get your address | Check `SSH_DOMAIN`, `SSH_PORT` and `DOMAIN` in the override, then `docker compose up -d` |
| `git push` over HTTPS asks for a password and then fails | 2FA is on, so HTTPS needs a token, not your password | Switch to the SSH link: `git remote set-url origin ssh://git@YOUR-SERVER:222/YOUR-USERNAME/git-good.git` |
| `error: remote origin already exists` | Your folder already has an `origin` (probably GitHub) | `git remote rename origin github` first ([chapter 3, step 5](03-use-it-yourself.md#step-5-make-gitea-your-main-remote)) |
| The mirror **wiped something** on GitHub | A push mirror makes GitHub match Gitea exactly | Bring GitHub-only work into Gitea before syncing: `git pull github main`, then `git push` |
| The mirror stopped syncing | The GitHub token expired or was deleted | Make a new token, then in **Mirror Settings** edit the mirror's password |
| Claude Code doesn't see the Gitea tools | The server wasn't added in this folder, or the path or token is wrong | `claude mcp list`. Remove and re-add with `claude mcp remove gitea` |
| `token does not have at least one of required scope(s)` | The agent tried something its token doesn't allow | That's the token doing its job. Give it more scopes only if you mean to |
| A port you published in Docker is reachable even though ufw blocks it | Docker goes around ufw | Only publish ports you want public ([chapter 7](07-lock-it-down.md#2-a-firewall)) |
| Locked out of the server after the SSH lockdown | Passwords are off and your key isn't on the server | Use your host's web console (Hostinger has one in the VPS panel) to log in, delete `/etc/ssh/sshd_config.d/00-lockdown.conf`, `systemctl reload ssh`, then redo the key step |
| `nano: command not found` | No nano installed | `apt-get install -y nano` on the server, or use any editor you like |

## Still stuck?

- `docker compose logs -f server` shows what Gitea is doing right now.
- `docker compose ps` shows whether both containers are running.
- Gitea's docs: [docs.gitea.com](https://docs.gitea.com). The Gitea MCP server: [gitea.com/gitea/gitea-mcp](https://gitea.com/gitea/gitea-mcp).
