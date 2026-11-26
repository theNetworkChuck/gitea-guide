# 5. Do it again with local AI

**Video:** 18:09 to 18:46, and the payoff at 20:16
**What you'll do:** run the same issue → pull request loop with an AI model running on your own computer. Your Git server, your model, your machine.

Everything from [chapter 4](04-connect-your-agent.md) stays the same: the same bot account, the same token, the same Gitea MCP server. Only the brain changes.

## What you need

- **[Ollama](https://ollama.com)**, which runs AI models locally.
- **A computer with a lot of memory.** The video uses Google's **Gemma 4 31B** (`gemma4:31b`), about 19 GB on disk. It needs a Mac with plenty of unified memory or a big GPU. Smaller models can run the loop too, but in our tests the small ones skipped the Gitea tools and just claimed they'd opened a pull request. Check the pull request is real.
- **Patience.** The cloud model took about 30 seconds. The local one took a few minutes.

## Step 1: Get the model

```bash
ollama pull gemma4:31b
```

## Step 2: Start Claude Code on the local model

From your project folder:

```bash
cd ~/gitgood
ollama launch claude --model gemma4:31b
```

Ollama starts Claude Code with the local model as its brain. Your Gitea MCP server from chapter 4 is already there.

## Step 3: Give it an issue

In Gitea, **New Issue**:

- Title: `horrific ending`
- Body: `Add a horrific, terrifying, crazy twist ending to zombiestory.md.`

Note the number (#3 in the video), then tell the local agent:

```
Work issue number 3 for git-good on Gitea. Create it on a new branch and create a pull request.
```

Press **Ctrl+O** to watch everything it's doing. Then wait. Go set up the [mirror](06-mirror-to-github.md) while it works; that's what the video does.

## Step 4: Merge it

When it says the pull request is open, review and merge it in Gitea exactly like chapter 4, then on your computer:

```bash
git checkout main
git pull
```

No cloud AI touched any of that. Just your server and your computer.

## If it's crawling

The Gitea MCP server gives the agent about 50 tools by default, and a local model reads all of their descriptions on every step. You can give the local agent only the issue and pull request tools by adding `-S issue,pull_request` to the end of the MCP line (re-add it with `claude mcp remove gitea` first):

```bash
claude mcp add gitea -e GITEA_HOST=https://YOUR-SERVER -e GITEA_ACCESS_TOKEN=THE-BOTS-TOKEN -- ~/Downloads/gitea-mcp -S issue,pull_request
```

In our test (on gitea-mcp 1.11.0), that cut what Gemma had to read on each step from about 58,000 tokens to about 14,000, and the same job finished in 2 minutes 21 seconds.

> [!TIP]
> Keep the local model's Claude Code plain. In our tests it choked (an error from Ollama) when Claude Code loaded a big pile of extra instructions and plugins, and worked fine with a clean setup.

**Next:** [6. Mirror to GitHub](06-mirror-to-github.md)
