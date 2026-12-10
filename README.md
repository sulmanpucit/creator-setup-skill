# Creator setup: a skill for Claude

By [Smarter with Salman](https://www.youtube.com/@smarterwithsalman). AI explained by an engineer.

This skill guides you from no channel at all to finished profiles on the platforms you choose: name, handle, bio, profile picture, banner and settings. It works for YouTube, TikTok, Instagram, Facebook, X and LinkedIn.

You don't need to be technical. If you can use a computer or a phone, you can use this.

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

### Claude app (web or desktop)

1. Download [`creator-setup.zip`](creator-setup.zip) from this repository.
2. In Claude, open **Customize**, then **Skills**, and upload the zip.
3. Code execution has to be switched on in your Claude settings for skills to work.

The menu labels in the app change from time to time. If you can't find the upload button, look for "Skills" in the settings or customize area.

## How to use it

Install it first (see above). After that, you only have to ask. You never paste a prompt: Claude already has the instructions.

1. Open a new chat in Claude.
2. Type: **Use the creator setup skill to help me start a channel.**
   Naming the skill makes sure Claude uses it. A shorter "help me start a channel" usually works too. In Claude Code you can also type `/creator-setup:creator-setup`.
3. Claude tells you what it can do on your computer, then asks a few questions about you and what you want to make. Answer in your own words.
4. From there it works through the steps one at a time. It stops and asks whenever it needs a decision, a login or a verification code from you.

Good to know:

- **Stopping and continuing.** You can stop at any point. Next time, say "continue my channel setup". In Claude Code it picks up from its progress file. In the Claude app, go back to the same chat.
- **Already have accounts?** Say so when it asks. It renames them so you keep your followers.
- **Only want one part?** Ask for it directly, for example "use the creator setup skill to write my bio" or "make my banner".
- **Something looks wrong?** Tell Claude in plain words what you see. It checks the live profile and fixes it.

## Without installing anything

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
