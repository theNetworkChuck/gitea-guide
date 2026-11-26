# 1. Get a server

**Video:** 1:46 to 3:48
**What you'll do:** get a fresh Ubuntu server that's always on and that you and your agents can reach, then log in to it over SSH.

Self-hosting means you host it. Microsoft isn't doing it for you anymore. So you want somewhere reliable (it stays up) and reachable (from your computer and from your agents). Two ways to get there:

| Option | Good for | Notes |
|--------|----------|-------|
| **A cloud VPS** (the video) | Reachable from anywhere, gets a real HTTPS certificate | Hostinger gives every VPS a free address, so no domain needed |
| **A VM in your home lab** | Keeping it all at home | Fine on your home network. [Chapter 2](02-install-gitea.md) has a home lab version of the install |

Either way, you end up at the same place: a fresh Ubuntu server and a terminal logged in to it.

## Step 1: Buy the VPS

1. Go to [hostinger.com/networkchuckbf](https://hostinger.com/networkchuckbf).
2. Pick **KVM 2** (that's the one in the video).
3. At checkout, put in coupon code **NETWORKCHUCK**.
4. For the operating system, pick plain **Ubuntu 26.04 LTS**. Not an app template: we install Gitea the way Gitea's own docs say, so you know every piece.
5. Pick a location close to you.
6. **Create a root password** and save it in your password manager. You log in with it for now. [Chapter 7](07-lock-it-down.md) switches the server to SSH keys only.
7. Finish setup and let it brew (a few minutes).

## Step 2: Find your server's address

In Hostinger's panel, **Manage** your new VPS. You'll see a hostname like `srv1234567.hstgr.cloud`. Hostinger made it for you and it already points at your server. That's **`YOUR-SERVER`** for the rest of this guide.

Have your own domain? Point it at the server's IP and use that instead. The video skips it to keep things simple.

Home lab: your server's address is its IP, like `192.168.4.3`. Give it a fixed IP (a DHCP reservation on your router) so it doesn't move.

## Step 3: Log in

Hostinger shows the SSH command on the VPS overview page. It looks like this:

```bash
ssh root@YOUR-SERVER
```

The first time, SSH asks if you trust the server's fingerprint. Type `yes`. Then the root password.

You're in when the prompt ends in `#`.

Home lab: Ubuntu Server logs you in as the user you made during install, not root. Log in as that user, then run `sudo -i` so you're root for the server steps in this guide.

> [!WARNING]
> Right now your server is on the internet and anyone can try to log in with a root password. We're fixing that in [chapter 7](07-lock-it-down.md). Install first, lock down at the end, but **don't skip the end**.

**Next:** [2. Install Gitea](02-install-gitea.md)
