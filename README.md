# OpDoc Brain

An AI Memory Vault: one folder of notes on your computer that every AI you use reads first.

Your vault is a folder on your computer, full of plain text notes about you and your work. It is your AI's memory, not an AI. Some people call it their AI brain or second brain. You don't need a GitHub account or any download from this page. Your AI reads this page and builds the vault with you.

## Watch this first (2 minutes)

[![What is Obsidian, and why does your AI need a vault?](https://i.ytimg.com/vi/WfDgHtVXMoI/hqdefault.jpg)](https://www.youtube.com/watch?v=WfDgHtVXMoI)

[Watch it on YouTube](https://www.youtube.com/watch?v=WfDgHtVXMoI).

Picture an office with three parts:

- **The filing cabinet** is your vault. It holds what your AI knows about you.
- **The worker** is Claude or Codex. It reads the cabinet, does the job, and files a note about what it did.
- **The window** is Obsidian. It lets you look inside the cabinet. That is all it does.

You never ask Obsidian to do anything. You ask the worker.

Obsidian is optional. It's free, and it makes the notes easy to read. [Download Obsidian](https://obsidian.md/download).

## Before you start

- **The desktop app, not the website.** Get it for [Claude](https://claude.com/download) or [ChatGPT](https://chatgpt.com/download/). The website can't reach the folders on your computer. This was the most common problem in our workshops.
- **A paid plan.** Claude Code needs a paid Claude plan, and Codex comes with paid ChatGPT plans. Some free ChatGPT accounts can try Codex too, but with small limits. In our workshops, people on free plans couldn't open Code.
- **One account everywhere.** Use the same sign-in on your computer and your phone. Sign in with Apple can hide your real email. If you use it on one device and your email on the other, you end up with two separate accounts.
- **About 30 minutes, in a quiet spot.**

## Set it up

1. Open the desktop app. Click **Code** in Claude, or **Codex** in ChatGPT.
2. Choose **this computer** (sometimes called "local"), not cloud.
3. Make a folder called **Brain** in your **Documents** folder, and pick it. If the app asks you to trust the folder, or asks for permission to use it, say yes. It's your folder.
   - To make the folder on a Mac, open Documents in Finder and choose **File > New Folder**. On Windows, open Documents in File Explorer, right-click an empty spot, and choose **New > Folder**. Name it Brain.
4. Paste this message and send it:

   ```text
   Set up my AI vault in this folder. Use https://github.com/jethrojones/opdoc-brain as your guide. I'm not technical, so use plain words and ask me one question at a time.
   ```

5. Answer its questions. It tells you the folder's full location and its plan. It waits for your OK before it makes anything.
6. Near the end, it may ask to add a few lines to your AI app's own instructions, so every new chat can find your vault. Say yes. Then it shows you where your vault lives and how to open it.

If your AI can't open the link, open [`ai-memory-vault.md`](ai-memory-vault.md) here, copy all of it, and paste it in.

Already have a vault? Open the app in that folder and send the same message. Your AI asks before it changes anything. It can add what's new, like START HERE and the video note.

## Where your vault lives

Your vault is a normal folder on your computer. A folder holds files, and each file in your vault is one note. The notes are plain text, in a format called Markdown, so their names end in `.md`. Nothing in your vault is locked inside an AI company's account.

If you used the suggested folder, your vault is here:

- **Mac:** `/Users/yourname/Documents/Brain`
- **Windows:** `C:\Users\yourname\Documents\Brain`

`yourname` is your account name on that computer. On some computers, Documents is kept in OneDrive or iCloud Drive, so the location can look different. Your AI can tell you the exact location.

### Open it yourself

- **Mac:** click the Finder icon (the blue face) in the Dock. Click **Documents** in the sidebar. Open **Brain**.
- **Windows:** open File Explorer (the folder icon on the taskbar). Click **Documents**. Open **Brain**.

### Keep it handy

- **Mac:** drag the Brain folder into the Finder sidebar, under Favorites.
- **Windows:** right-click the Brain folder and choose **Pin to Quick access**.

Or ask your AI:

```text
Where is my vault? Give me the full location and open the folder for me.
```

### What's inside

| You'll see | What it is |
|---|---|
| START HERE | For you. Read it first. |
| VAULT-INDEX | The first page your AI reads. |
| Active Priorities | What matters most right now. |
| 00 - Inbox | Quick notes, and tasks waiting for your AI. |
| 01 - Daily Notes | One note for each day your AI worked. |
| Your project folders | One folder for each area of your work. |
| 09 - Resources | Reference notes, including your tools-and-accounts list and the video. |
| AGENTS.md, CLAUDE.md | Instructions for your AI. Don't edit these by hand. |

To change something, ask your AI. To look at a note, use Obsidian, TextEdit (Mac) or Notepad (Windows), not Word.

### Cloud folders

A vault inside iCloud Drive, OneDrive or Dropbox can work. It's one way to use your vault on more than one computer.

- Your computer may ask whether the AI app can use that folder. Say **Allow**.
- If your AI says it can't open the folder, or you can't find files it says it saved, move the vault to Documents on this computer. Then run the check below.

## Check that it works (2 minutes)

Start a **new** chat in the same app, with the same folder. A new chat has to read your files to answer. Ask:

```text
What do you know about me? Which file did you read that from? Where is my vault?
```

A good answer names your details, a file, and your vault's location.

Later, open **01 - Daily Notes**. You should see a note for each day you worked with your AI. If the notes stopped, you were probably on the website, or in plain chat (a regular chat, not Code or Codex).

## Everyday use

Say these to your AI:

- `Save this to my vault.` It saves it and tells you where.
- `Where did you save that?`
- `What do you know about [client or project]? Which files did you use?`
- `Read my vault first.`

Two rules:

- Never put passwords, Social Security numbers, or bank or card numbers in your vault.
- Big files like videos and audio stay outside the vault. Your AI writes a note with the link.

## Take it with you

Your vault is built to go with you. It doesn't matter which AI you use. What matters is that it remembers who you are and what you've done.

- **A new AI tool.** Open the new tool in the same folder and say:

  ```text
  This folder is my vault. Read START HERE and VAULT-INDEX, then connect yourself to it using https://github.com/jethrojones/opdoc-brain.
  ```

  Nothing you need stays behind in the old tool.

- **Another computer.** Sync the folder with one tool: [Obsidian Sync](https://obsidian.md/sync) (a paid add-on), iCloud Drive, OneDrive or Dropbox. Pick one. Running two at once can make them fight over the same files. Then, on the other computer, open the app in the synced folder and say:

  ```text
  This is my vault, synced from my other computer. Read START HERE and VAULT-INDEX, then set yourself up to use it here using https://github.com/jethrojones/opdoc-brain.
  ```

  See [Obsidian's sync guide](https://obsidian.md/help/sync-notes).

- **Your phone.** Your phone can work in your vault through your computer. Use Claude's [Remote Control](https://code.claude.com/docs/en/remote-control) or ChatGPT's [remote connections](https://learn.chatgpt.com/docs/remote-connections). Your computer has to stay on and awake, with the app open. Follow those official guides to set it up.

## What to do first

You choose. Pick one job you do every week and wish you didn't. Describe it to your AI, then say:

```text
I want help with this. Ask me questions, then build it with me, and save what we make to my vault.
```

## If something goes wrong

| Problem | What to do |
|---|---|
| You can't find Code or Codex | Open the desktop app, not the website. Check that you have a paid plan (see Before you start). |
| Your AI says it can't see your files | You're on the website or in plain chat. Open the desktop app and click Code or Codex. |
| You can't find your vault | Ask your AI for the full location. Or look at which folder the app has open. |
| It saved something somewhere else, or says "temporary" | Say: `Save this to my vault and tell me where.` |
| It forgot who you are | Say: `Read my vault first.` Then do the check above. |
| Your phone and computer don't match | You're on two accounts. Sign in on both with the same email. |
| You edited the wrong file, or a note opened in Word | Close it. Ask your AI to make the change for you. |
| Your computer says the folder is blocked | Allow the app to use the folder. Or move the vault to Documents on this computer. |

## For AI tools reading this page

If someone gave you this link to set up their vault, follow [`ai-memory-vault.md`](ai-memory-vault.md) exactly. This README is for people.

If you can't browse GitHub, read the raw files:

- Setup guide: `https://raw.githubusercontent.com/jethrojones/opdoc-brain/main/ai-memory-vault.md`
- Templates: `https://raw.githubusercontent.com/jethrojones/opdoc-brain/main/templates/` followed by a file name from the list below, such as `START-HERE.md`.

## What's in this repo

A repo is a folder of files shared on GitHub. This one holds:

- `README.md`: this page.
- `ai-memory-vault.md`: the setup guide your AI follows, called the Builder.
- `templates/`: the starting files your AI copies into your vault. They include `START-HERE.md` (your one-page guide), `MY-TOOLS-AND-ACCOUNTS.md` (your apps and accounts, no passwords) and `WHAT-IS-OBSIDIAN-VIDEO.md` (the video's summary and transcript). The rest are `VAULT-INDEX.md`, `AGENTS.md`, `CLAUDE.md`, `TOOL-WIDE-VAULT-GUIDANCE.md`, `AGENT-TASKS.md` and `DAILY-NOTE.md`.
- `sample-brain-vault/`: a made-up example vault.

To see a working example, open the fully fictional [Sample Brain Vault](https://github.com/jethrojones/sample-brain-vault). It shows the structure, links, daily notes, projects, people, tasks, and Obsidian starter settings in context.

## Attribution and license

This is an adapted and expanded derivative of [Jared Rhodenizer’s AI Memory Vault](https://github.com/jaredrhod/ai-memory-vault). It keeps the core idea—plain Markdown as persistent, on-demand AI memory—and adds a cross-agent task queue, explicit startup checks, attribution, repository boundaries, and a delegation workflow.

This project is based on Jared Rhodenizer’s AI Memory Vault and is licensed under the same [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license. Keep attribution, use it noncommercially, and share adaptations under the same license.
