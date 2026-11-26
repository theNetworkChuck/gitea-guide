# 3. Use it yourself

**Video:** 8:41 to 13:31
**What you'll do:** make a repo in Gitea, give Gitea your SSH key, make Gitea your repo's main remote, and push your code to it.

This chapter runs **on your own computer** (and in the browser), not on the server.

## Step 1: Make a repo in Gitea

Top right, click **+** and pick **New Repository**.

- **Repository Name:** `git-good` (or whatever your project is called)
- **Visibility:** your call. With **Require sign-in to view pages** on (chapter 2), nobody can see anything on your server unless you give them an account, so the video leaves it unticked. Tick **Make repository private** if you plan to add other people later.

Click **Create Repository**. You get an empty repo page. Looks familiar, right?

## Step 2: Get your SSH key

You'll push over SSH, so Gitea needs your public key. Check if you already have one:

```bash
cat ~/.ssh/id_ed25519.pub
```

If it prints a line starting with `ssh-ed25519`, you have one. Skip to Step 3.

If it says `No such file`, make one and press **Enter** through the questions:

```bash
ssh-keygen -t ed25519
```

Then print it:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the whole line. That's your **public** key, safe to share. The file without `.pub` is your **private** key. It never leaves your computer.

> [!NOTE]
> Windows PowerShell has `ssh-keygen` and `cat` built in, and `~` works there too, so the same commands work.

## Step 3: Add the key to Gitea

1. Click your avatar (top right), then **Settings**.
2. On the left, **SSH / GPG Keys**.
3. **Add Key.** Name it (the video uses `mine`), paste your key, **Add Key**.

### Verify the key (optional)

Gitea shows a **Verify** button next to the new key. It proves the key is really yours by asking you to sign a token. Click **Verify**, copy the command it shows for your system, and change the end to point at your key. On Mac and Linux it looks like:

```bash
echo -n 'THE-TOKEN-GITEA-SHOWS' | ssh-keygen -Y sign -n gitea -f ~/.ssh/id_ed25519
```

Paste the whole `-----BEGIN SSH SIGNATURE-----` block it prints back into Gitea and click **Verify**. Gitea also shows Windows PowerShell and CMD versions.

> [!TIP]
> Gitea's command ends in `/path_to_PrivateKey_or_RelatedPublicKey`. That's a placeholder, not a real path. In the video, the first try failed because of it. Replace it with `~/.ssh/id_ed25519` (Windows PowerShell: `$env:USERPROFILE\.ssh\id_ed25519`, CMD: `%USERPROFILE%\.ssh\id_ed25519`).

## Step 4: Check that Gitea knows you

Gitea's SSH is on port **222** (port 22 is the server's own SSH).

```bash
ssh -T -p 222 git@YOUR-SERVER
```

Type `yes` to the fingerprint question the first time. You should see:

```
Hi there, YOUR-USERNAME! You've successfully authenticated with the key named mine, but Gitea does not provide shell access.
```

That's a pass. The "no shell access" part is normal.

## Step 5: Make Gitea your main remote

Go into your project folder (from the Git video it's `gitgood`):

```bash
cd ~/gitgood
git log --oneline
```

See which remotes it already has:

```bash
git remote -v
```

**If it already has an `origin` pointing at GitHub**, first grab anything that's only on GitHub (this matters for the mirror in [chapter 6](06-mirror-to-github.md)), then rename GitHub out of the way:

```bash
git pull
git remote rename origin github
```

GitHub is still there, now named `github`. Nothing on GitHub changes.

Now get Gitea's address for your repo: on the repo page, click **SSH** (not HTTPS) next to the clone box and copy the link. Add it as the new `origin`:

```bash
git remote add origin ssh://git@YOUR-SERVER:222/YOUR-USERNAME/git-good.git
git remote -v
```

You should see `origin` pointing at your server (and `github` pointing at GitHub, if you had one).

> [!TIP]
> Use the **SSH** link, not HTTPS. Once you turn on 2FA in [chapter 7](07-lock-it-down.md), pushing over HTTPS with your password stops working. SSH keeps working.

No GitHub, or a brand new folder? Skip the rename. If the folder isn't a Git repo yet, `git init -b main`, `git add .` and `git commit -m "first commit"` first, then the `git remote add origin` line above.

## Step 6: Push

```bash
git push -u origin main
```

`-u` makes `origin main` the default, so from now on a plain `git push` goes to Gitea.

Refresh the repo page in Gitea. Your files, your commit history, all of it. You just pushed your first repo to your own GitHub.

Click around: **Code**, **Issues**, **Pull Requests**, the commit history from the Git video. It looks like GitHub on purpose.

**Next:** [4. Connect your AI agent](04-connect-your-agent.md)
