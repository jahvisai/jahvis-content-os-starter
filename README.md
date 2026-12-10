# JAHVIS Content OS Starter: a content folder for Claude

This folder keeps your brand, ideas, scripts, videos and posted work in 1 place. It is free, and you do not need to code.

You answer up to 10 questions. Then Claude can suggest post ideas and write a script in your words.

**You need:** a computer and the Claude desktop app with a paid plan (or Claude Code in Terminal, the app where you type commands). You need no other paid tool.

## Get the folder

Pick 1 way.

### Way 1: Claude gets it for you

1. Make a folder for your work, like `work`, or use the one you have.
2. Open that folder in Claude: **Code** tab, **+ New**, then choose the folder next to the message box.
3. Send this:

```
Get my content folder from https://github.com/jahvisai/jahvis-content-os-starter

1. Download the repo as a ZIP and unzip it in a temporary folder.
2. Copy its "content" folder into this folder. Include the hidden files, like .claude and .gitignore.
3. If I already have a "content" folder here, stop. Show me what is in it and ask me what to do. Do not replace any file.
4. Delete only the temporary download.
5. Show me the main folders inside "content".
```

### Way 2: Download it yourself

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Open the ZIP. Drag the whole `content` folder into your work folder. Leave the other files.

## Set it up

1. Start a **new** session (a new chat) and open the `content` folder itself, not the folder above it. Claude then finds the 5 skills. (A skill is a saved set of steps that Claude follows.)
2. Claude may ask if you trust the folder. That means you let it use the settings and skills in there. Read `content/.claude/settings.json` first if you like, then say yes.
3. Say: **"Set up my content folder"**
4. Answer 1 question at a time. Have your prices and 2 or 3 posts or emails you wrote yourself ready to paste.
5. Say: **"Pick ideas"**, then **"Write a script for my top idea"**.

What to say next, and where each post goes: [`content/START-HERE.md`](content/START-HERE.md).

## What is in the folder

| Folder or file | What it holds |
|---|---|
| `START-HERE.md` | What to say, in order, and where each post is |
| `my-rules.md` | Your rules for Claude. We never change it |
| `brand/` | Your voice, audience, offer, proof, pillars (the topics you post about), funnel (the job and the ask of each post), look and Instagram profile |
| `research/` | Your idea board, creators you study, and what your posts taught you |
| `pipeline/` | Posts in progress. Each post is 1 folder that moves from `scripts` to `editing` to `ready` |
| `library/` | Posted work and its numbers |
| `footage/` | Your raw clips. They stay on your computer and never go to GitHub |
| `systems/` | The tools you build in the course, 1 folder each |
| `AGENTS.md`, `CLAUDE.md` | The map that Claude reads in each session |

## Which folder to open

- To **use** your content folder, open `content`.
- To **build or fix** a system, open `content/systems/` and the system's name, like `content/systems/video-editor`.

## The 5 skills

Say the words, or type the name.

| Skill | Say | What it does |
|---|---|---|
| `/content-setup` | "Set up my content folder" | Asks up to 10 questions and saves each answer |
| `/content-check` | "Check my content folder" | Finds what is missing. Changes nothing |
| `/pick-ideas` | "Pick ideas" | Suggests 5 ideas and saves the ones you pick |
| `/write-script` | "Write a script for my top idea" | Writes 1 script and checks its facts |
| `/weekly-review` | "Review my week" | Compares your posts. Saves a lesson only after your yes |

## Safe settings

`content/.claude/settings.json` sets these limits for sessions you open in `content`:

- Claude asks before it changes files or runs most commands. Auto mode and bypass mode, which skip those questions, are off.
- Claude asks each time before it uses a connected app, like a posting tool.
- Claude's file tools cannot open `.env` files. Those files hold your keys (passwords for apps).

Each folder in `systems/` has its own settings file. It also blocks `.env` files in that folder and asks before connected apps. It does not turn off auto or bypass mode.

These limits lower the risk, but a script you let Claude run can still read a file. So read what Claude asks before you say yes.

## Get updates (optional)

The 5 skills also come as a plugin (an add-on that can update itself). You get our fixes, and your own files stay the same. Run these in Terminal, or ask Claude to run them:

```bash
claude plugin marketplace add jahvisai/jahvis-claude-code-starter
claude plugin install jah-content-os@jahvis
```

Then delete the 5 skill folders in `content/.claude/skills`. The plugin has the same 5. Start a new session. The names now start with the plugin name, like `/jah-content-os:content-setup`. You can still say the same words.

To get updates by themselves, type `/plugin`, open **Marketplaces**, choose `jahvis` and turn on auto-update.

## Learn more

The lessons are in the JAHVIS AI community: https://www.skool.com/jahvis-ai

MIT License. Use it and change it.
