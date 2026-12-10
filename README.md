# Creator setup: a skill for Claude

By [Smarter with Salman](https://www.youtube.com/@smarterwithsalman). AI explained by an engineer.

This skill guides you from no channel at all to finished profiles on the platforms you choose: name, handle, bio, profile picture, banner and settings. It works for YouTube, TikTok, Instagram, Facebook, X and LinkedIn.

Plan for one focused evening.

## What it does

1. Checks what Claude can do on your computer and adapts. If Claude can control your browser, it makes the changes for you. If not, it gives you click-by-click steps.
2. Asks who you are and what you want to make.
3. Suggests names and checks the handle is free on every platform before showing it to you.
4. Claims the handles, renaming accounts you already have so you keep your followers.
5. Writes your bio and display name.
6. Designs one banner, waits for your approval, then makes one for each platform.
7. Applies sensible profile settings.
8. Ends with a status table, a pending list and three ideas for your first video.

It keeps a progress file, so you can stop and continue another day.

## You stay in control

- You type every password and verification code yourself. Claude never asks for them.
- Claude asks before anything that deletes content, makes something public, accepts terms, costs money or sends a message.

## Install

### Claude Code

One command:

```
claude plugin install creator-setup --marketplace sulmanpucit/creator-setup-skill
```

Or, inside a Claude Code session:

```
/plugin marketplace add sulmanpucit/creator-setup-skill
/plugin install creator-setup@smarterwithsalman
```

Then start it by typing `/creator-setup:creator-setup`, or just say "help me start a channel".

### Claude app (web or desktop)

1. Download [`creator-setup.zip`](creator-setup.zip) from this repository.
2. In Claude, open **Customize**, then **Skills**, and upload the zip.
3. Code execution has to be switched on in your Claude settings for skills to work.
4. Start a new chat and say "help me start a channel".

The menu labels in the app change from time to time. If you can't find the upload button, look for "Skills" in the settings or customize area.

### Without installing anything

The same job is available as a prompt you paste into a chat: [Start your creator journey: the setup prompt](https://claude.ai/artifact/M5DjXaf9mbJjS6tWbJ7gW5).

## Prompt or skill?

| | Prompt | Skill |
|---|---|---|
| How you get it | Copy the text | Install once |
| How you use it | Paste it each time | Just ask |
| Where it works | Any AI chat | Claude |
| What it carries | Text only | Instructions, a banner template and a platform checklist |
| Stopping and resuming | Start over | Picks up from the progress file |

## What is in this repository

```
.claude-plugin/marketplace.json      lets Claude Code install from this repository
plugins/creator-setup/
  .claude-plugin/plugin.json
  skills/creator-setup/
    SKILL.md                         the instructions Claude follows
    references/platform-checklist.md what to set and check on each platform
    assets/banner-template.html      the banner layout
creator-setup.zip                    the same skill, packaged for the Claude app
```

## Follow along

- YouTube: [@smarterwithsalman](https://www.youtube.com/@smarterwithsalman)
- TikTok: [@smarterwithsalman](https://www.tiktok.com/@smarterwithsalman)
- Instagram: [@smarterwithsalman](https://www.instagram.com/smarterwithsalman/)
- Facebook: [Smarter with Salman](https://www.facebook.com/smarterwithsalman)
- X: [@smarterwsalman](https://x.com/smarterwsalman)

If this helped you, a star on the repository helps other people find it.

## Licence

MIT. See [LICENSE](LICENSE).
