# 4. Connect your AI agent

**Video:** 13:31 to 18:09
**What you'll do:** give your AI agent its own Gitea account and token, connect it through Gitea's official MCP server, then hand it an issue and watch it branch, push and open a pull request you merge.

The video uses **Claude Code**. Any agent that supports MCP servers works; only the "add the server" command (Step 5) is different.

## Why the agent gets its own account

When the agent talks to Gitea, you want it to show up as itself, not as you. Its issues, pull requests and comments carry its name, and its token only does what you allow. If something goes sideways, you delete one token, not your own login.

> [!NOTE]
> The agent works inside **your** project folder, so its commits use your Git name and email and get pushed with your SSH key. Everything it does on the Gitea website (pull requests, comments) shows up as the agent.

## Step 1: Make the agent's account

1. Click your avatar (top right), then **Site Administration**.
2. **Identity & Access**, then **User Accounts**, then **Create User Account**.
3. **User Type:** **Bot**. Give it a name (the video's is `leon`) and an email address. Any address works; it just can't be one another account already uses.
4. **Create User Account.**

## Step 2: Make its token

Bot accounts can't sign in, so you make their token right here as the admin. On the bot's page (you land there after creating it), find **Manage Access Tokens** → **Generate New Token**.

- **Token Name:** anything (the video's is `accessallthestuff`)
- **Repository and Organization Access:** **All (public, private, and limited)**
- **Permissions:** what you give it is what it can do.

| Option | Pick | Notes |
|--------|------|-------|
| What the video did | **Read and Write** on everything | Easiest. The agent can do anything you can, except site admin |
| Tighter (we tested this works for this whole chapter) | **issue**: Read and Write, **repository**: Read and Write, **user**: Read. Everything else No Access | If the agent tries something outside that, like making a new repo, Gitea refuses it |

Click **Generate Token** and **copy it now**. Gitea only shows it once. Keep it somewhere safe; it's a password.

## Step 3: Give the agent your repo

The agent needs permission on the repo to push branches and open pull requests. In the video this step comes later, after the first try fails. Do it now and skip that.

1. Open your `git-good` repo, **Settings**, then **Collaborators**.
2. Type the bot's name, add it, and give it **Write**.

## Step 4: Download the Gitea MCP server

The Gitea MCP server is Gitea's official tool for letting AI agents talk to Gitea. It runs on **your computer**, next to your agent. Get it from [gitea.com/gitea/gitea-mcp/releases](https://gitea.com/gitea/gitea-mcp/releases): pick the newest release and the file for your system.

| You're on | File |
|-----------|------|
| Mac, Apple silicon | `gitea-mcp_Darwin_arm64.tar.gz` |
| Mac, Intel | `gitea-mcp_Darwin_x86_64.tar.gz` |
| Linux | `gitea-mcp_Linux_x86_64.tar.gz` (or `_arm64`) |
| Windows | `gitea-mcp_Windows_x86_64.zip` (or `_arm64`) |

On a Mac or Linux, from the terminal (swap in the newest version number and your file):

```bash
cd ~/Downloads
curl -LO https://gitea.com/gitea/gitea-mcp/releases/download/v1.13.0/gitea-mcp_Darwin_arm64.tar.gz
tar -xzf gitea-mcp_Darwin_arm64.tar.gz
./gitea-mcp --version
```

On Windows, download the `.zip` in your browser and extract it. You get `gitea-mcp.exe`.

## Step 5: Add it to Claude Code

Go to your project folder and add the server. Put in your server's address and the bot's token from Step 2:

```bash
cd ~/gitgood
claude mcp add gitea -e GITEA_HOST=https://YOUR-SERVER -e GITEA_ACCESS_TOKEN=THE-BOTS-TOKEN -- ~/Downloads/gitea-mcp
```

- `gitea` is the name Claude Code knows it by.
- `-e` sets the two settings the server reads: where Gitea is, and the token.
- Everything after `--` is the program to run.

On Windows, the end of that line is the path to the `.exe`, like `-- C:\Users\YOU\Downloads\gitea-mcp.exe`.

Using a different agent? The setup is always the same three things: the program (`gitea-mcp`), `GITEA_HOST`, and `GITEA_ACCESS_TOKEN`. The [gitea-mcp README](https://gitea.com/gitea/gitea-mcp) has examples for VS Code, Cursor and others.

> [!NOTE]
> Home lab (no HTTPS)? `GITEA_HOST` is `http://YOUR-SERVER-IP:3000`.

## Step 6: Check it works

Start Claude Code in your project folder:

```bash
claude
```

Ask it:

```
Use the gitea MCP and tell me how many issues are open on git-good.
```

The first time it uses a Gitea tool, Claude Code asks permission. Say yes. You should get an answer (zero, for now). In the video, the agent also noticed whose token it was using: "your account came back as leon."

Want to check the connection from the terminal instead? `claude mcp list` shows `gitea` and whether it connected.

## Step 7: Give it work with an issue

An issue is a to-do item on your repo. It's the best way to hand an agent a job: it's written down, it has a number, and the agent can comment on it.

1. In Gitea, open `git-good`, **Issues**, **New Issue**.
2. Title: `zombie story`. Body: `Add a hilarious moment to our zombiestory.md file.` (Use anything that makes a visible change in your project.)
3. **Create Issue.** Note its number (#1).

Now tell your agent:

```
Work issue number 1 on git-good in Gitea. Commit on a new branch, push it, and create a pull request.
```

It reads the issue through the MCP server, makes a branch, edits the file, commits, pushes the branch to Gitea, and opens a pull request that closes the issue.

## Step 8: Review and merge

Open the pull request (the agent gives you the link, or go to **Pull Requests**). Click **Files Changed** to see exactly what it did. Lines starting with `+` were added, `-` removed.

Happy with it? Click **Create merge commit** (the merge button), then confirm. The pull request merges and issue #1 closes by itself.

Not happy? Click **Review**, choose **Request changes** and say what to fix, then tell your agent "I left a review on the pull request." It reads the review, pushes a fix to the same branch and replies.

## Step 9: Bring your folder back to main

The agent left your folder on its branch. Come back and pull the merged work:

```bash
git checkout main
git pull
```

Open `zombiestory.md`. The agent's line is there.

**Next:** [5. Do it again with local AI](05-local-ai.md)
