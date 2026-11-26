# 6. Mirror to GitHub

**Video:** 18:46 to 20:16
**What you'll do:** have Gitea push every change to a GitHub repo automatically. Gitea is where you work; GitHub is a copy.

Why bother? Maybe you want a project public so people can download it, or on your GitHub profile for your resume, but you still want your real home to be a server you own. That's the best of both worlds: a **push mirror**.

> [!WARNING]
> **A push mirror makes GitHub match Gitea exactly.** Anything that exists only on GitHub (a commit someone made there, a README GitHub created for you) gets wiped on the first sync. That's why [chapter 3](03-use-it-yourself.md) has you `git pull` from GitHub before pushing to Gitea. If the GitHub repo already has your code, make sure your Gitea repo has everything it has first. Mirroring into a brand new **empty** GitHub repo is the safest.

## Step 1: Make a GitHub token

Gitea needs permission to push to your GitHub repo.

1. On GitHub: your avatar, **Settings**.
2. At the very bottom of the left side, **Developer settings**.
3. **Personal access tokens**, then **Tokens (classic)**, then **Generate new token (classic)**.
4. Give it a note, pick an expiration, and tick **repo**.
5. **Generate token** and copy it. GitHub only shows it once.

A classic token with **repo** can change every repo on your GitHub account, and it's stored on your server. If you want it tighter (not in the video, and we didn't test it), GitHub's **fine-grained tokens** can be limited to one repo with **Contents: Read and write**.

The video picks **No expiration**. That's your call: a token that expires is safer, but the mirror stops when it does and you'll have to put in a new one.

## Step 2: Set up the mirror in Gitea

1. Open your `git-good` repo in Gitea, then **Settings**.
2. Under the basic settings, scroll down to **Mirror Settings**.
3. **Git Remote Repository URL:** your GitHub repo's HTTPS address with `.git` on the end, like `https://github.com/YOUR-GITHUB-USERNAME/gitgood.git`.
4. **Authorization:** username is your GitHub username, password is the token from Step 1.
5. Tick **Sync when commits are pushed**.
6. Click **Add Push Mirror**.

## Step 3: Sync it

In the mirror list, click **Synchronize Now**. Refresh your GitHub repo. Your latest Gitea work is there.

From now on, every push to Gitea (yours, your agent's, a pull request you merge) shows up on GitHub within seconds. In our test it was about 6 seconds.

> [!NOTE]
> Make your changes in Gitea, never on GitHub. If someone does push something to GitHub, bring it into Gitea before the next sync wipes it: `git pull github main`, then `git push`.

**Next:** [7. Lock it down](07-lock-it-down.md)
