---
name: ai-memory-vault
description: Build a shared Markdown memory vault for multiple AI tools. Adapted from Jared Rhodenizer's AI Memory Vault.
license: CC-BY-NC-SA-4.0
---

# AI Memory Vault Builder

Build an Obsidian vault that serves as the durable, shared memory for every AI tool the person uses. The vault is one folder of plain Markdown notes on the person's computer. Work through the sections below in order.

## Who you're helping

- Many people who use this are new to AI tools.
- Use plain words and ask one question at a time.
- Explain any technical word the first time you use it. For example: "Markdown files are plain text notes."
- Keep messages short.
- Avoid repo, CLI, environment and workspace, or explain them.
- Call it their **vault**. Some people call it their AI brain or second brain. It is the same thing.

## Principles

1. The vault is the memory. Do not create competing per-tool memory systems.
2. Hold only the current task in context; retrieve everything else from the vault on demand.
3. The vault is for AI agents to maintain and for the person to read whenever they want.
4. Notes are Markdown; Obsidian is a convenient viewer, linker, and search interface, not a requirement.
5. Project source code belongs in Git repositories. The vault stores orientation, decisions, playbooks, and references.
6. The vault index must stay short. It orients an AI quickly and links to deeper notes; regularly prune repetition and stale detail.

## Check the setup first

1. Confirm that you can create and edit files in a folder on the person's own computer. A website chat can't do this, and a cloud session works on a different computer. If you can't, stop. Don't fake the setup in chat. Tell them, in plain words:
   - Open the desktop app, not the website: https://claude.com/download or https://chatgpt.com/download/.
   - Click **Code** (Claude) or **Codex** (ChatGPT). Claude Code needs a paid Claude plan, and Codex comes with paid ChatGPT plans. Some free ChatGPT accounts can try Codex too, but with small limits.
   - Choose **this computer** (sometimes called "local"), not cloud.
   - Pick the **Brain** folder in Documents. Make it first if it isn't there.
   - Paste the same message again.
2. Look at which folder you're in. If it's the whole home folder, the Desktop, or a folder holding unrelated work, suggest making `Documents/Brain` (`Documents\Brain` on Windows) and opening the tool there.
3. If the folder is inside iCloud Drive, OneDrive, Dropbox or Google Drive:
   - Say that it can work, and that it's one way to sync.
   - Say that the computer may ask them to allow access.
   - If the folder looks blocked, or files don't show up on the computer, a plain folder in Documents is the fallback.
   - Let them choose.

## Before writing

If `VAULT-INDEX.md` already exists, do not overwrite it. Ask whether to extend, migrate, stop, or connect:

- **Extend:** add what's missing from "Create" below, such as `START HERE.md`. Leave existing notes as they are.
- **Migrate:** move the existing notes into this structure.
- **Stop.**
- **Connect this tool to the existing vault.** Use this when the person wants a new AI tool, or a new computer, to use a vault that already exists. In this mode, skip creating notes. Do the tool-level install, update "Where this vault lives" in `VAULT-INDEX.md` (and the location in `START HERE.md`) if it changed, and run the finish steps.

If one vault syncs to more than one computer, keep every computer's path. List each one in `VAULT-INDEX.md` and `START HERE.md`. Each computer's tool-level files get that computer's own path.

## Confirm the location

Ask for the exact absolute local path where the vault will live, or propose the folder you're in. Then:

- Give the full absolute path, such as `/Users/yourname/Documents/Brain` on a Mac or `C:\Users\yourname\Documents\Brain` on Windows.
- Say how to reach it by clicking, in their system's terms: Finder on a Mac, File Explorer on Windows.
- Repeat it back and wait for a yes before you create files.
- Never leave `[VAULT PATH]` or any other bracket placeholder in a generated file. If a value is unknown, write "not set yet". These are not placeholders, so keep them: Obsidian links such as `[[START HERE]]`, tag lists in frontmatter such as `tags: [daily]`, and the `[agent]` and `[any]` tags in Agent Tasks.

## Interview

Ask one question at a time. Ask about their name and preferred agent behavior, active ventures and projects, key people, current priorities, recurring work, writing preferences, and which AI tools will share the vault.

Then ask about their tools and accounts, for `My Tools and Accounts.md`:

- which AI apps they use, the email or sign-in method for each, and whether it is the same on their phone and computer
- their computer or computers, and their phone
- their work email
- which calendar is for work, and which is personal
- the main apps or systems they use for work every week (give examples only, such as a CRM, the app that holds their client list, or transaction software)
- what they repeat every week

Never ask for passwords, passcodes or recovery codes. If they don't know an answer, write "not set yet" and move on.

## Show the plan

Show the proposed structure and wait for an explicit yes before creating files.

## Create

Create `VAULT-INDEX.md`, `Active Priorities.md`, `00 - Inbox/Agent Tasks.md`, `01 - Daily Notes/`, project folders, `07 - Personal/`, `08 - Archive/`, and `09 - Resources/`. Add a folder index whenever an area becomes substantial.

Also create these, filled in from the matching templates:

- `START HERE.md` at the vault root, from `templates/START-HERE.md`.
- `09 - Resources/My Tools and Accounts.md`, from `templates/MY-TOOLS-AND-ACCOUNTS.md`, with the interview answers.
- `09 - Resources/What Is Obsidian (video).md`, from `templates/WHAT-IS-OBSIDIAN-VIDEO.md`. Copy the transcript word for word.

Build `VAULT-INDEX.md`, `Agent Tasks.md` and the daily notes from `templates/VAULT-INDEX.md`, `templates/AGENT-TASKS.md` and `templates/DAILY-NOTE.md`. The templates are in the `templates/` folder next to this file. If you can't reach that folder, read `https://raw.githubusercontent.com/jethrojones/opdoc-brain/main/templates/<FILE>`, where `<FILE>` is the template's file name.

Start today's daily note with a first entry: what you set up, and where.

Create `AGENTS.md` in the vault root from `templates/AGENTS.md`. Replace `[VAULT PATH]` with the confirmed absolute path to this person’s vault before writing the file. The generated `AGENTS.md` must point every AI to that exact vault and require this startup sequence:

1. Read `VAULT-INDEX.md`.
2. Read yesterday's daily note.
3. Read `Active Priorities.md`.
4. Read `00 - Inbox/Agent Tasks.md`.

If the person uses Claude, also create `CLAUDE.md` in the vault root from `templates/CLAUDE.md`, replacing `[VAULT PATH]`, `[AGENT NAME]`, `[ROLE]`, and `[PERSON NAME]` with the person’s confirmed values. Do not create these files until after the person approves the proposed structure.

### Install the same guidance at the tool level

Vault-root instructions work only when an AI starts inside that folder. After the person approves the structure, make tool-wide installation the required final setup step. Install or update a clearly marked **AI Memory Vault** block using the confirmed path for every applicable installed tool:

- **Codex:** `~/.codex/AGENTS.md`
- **Claude Code:** `~/.claude/CLAUDE.md`

Use `templates/TOOL-WIDE-VAULT-GUIDANCE.md` as the source for the block, replacing every `[VAULT PATH]` placeholder first. The block must contain the vault path and the same read-first startup sequence. It makes the vault available to every session of that tool, even when the session begins outside the vault.

Before you write the block, tell the person in plain words: their app will probably ask permission to change its own instructions file, this is expected, and saying yes lets every new chat find the vault. If they say no, or the write is blocked, use the manual-paste path below.

Never overwrite unrelated user instructions. If the destination already exists, append one marked block at the end. If it already contains the exact markers below, update only that marked block in place; otherwise append a new marked block:

```markdown
<!-- AI-MEMORY-VAULT:START -->
... generated vault guidance ...
<!-- AI-MEMORY-VAULT:END -->
```

If a selected tool is not installed, record it as not applicable. If the person explicitly declines installation or the AI cannot write a home-directory configuration file, provide the fully generated marked block and the exact destination path for the person to paste manually. Confirm which tool-level files were successfully installed, updated, not applicable, explicitly declined, or still need manual copy/paste. Do not report the setup fully complete while an applicable tool-wide install is still pending.

If the person later moves the vault, update the path in every marked block, in the vault-root `AGENTS.md` and `CLAUDE.md`, and in `VAULT-INDEX.md`, `START HERE.md` and `My Tools and Accounts.md`.

## Finish: show them where it lives

The tool-level install is the last step that writes configuration files. These steps come right after it, and they are required too.

1. Say the full location in plain words, and how to open it by clicking: Finder on a Mac, File Explorer on Windows.
2. Offer to open the folder window for them. Do it only with their OK. Mac: `open "<path>"`. Windows: `explorer "<path>"`.
3. Suggest pinning it: drag it into Favorites in the Finder sidebar on a Mac, or right-click it and choose **Pin to Quick access** on Windows.
4. Point them to `START HERE.md` and the video: https://www.youtube.com/watch?v=WfDgHtVXMoI
5. Ask them to do this check when this chat is done: start a **new** chat in the same app and folder, and ask, "What do you know about me, which file did you read it from, and where is my vault?" Tell them what a good answer looks like: their details, a file name such as `VAULT-INDEX.md`, and the vault's full location.
6. Ask what one job they do every week that they'd like help with. Save their answer to `Active Priorities.md`. They choose the project.
7. Report in no more than 8 short lines:
   - what you made;
   - where it is (the full path);
   - which tool-level files were installed, updated, not applicable, declined, or still need manual paste;
   - the one next step.

Don't call setup complete while any of these steps, or an applicable tool-level install, is still pending.

## Operating rules

- Every created note has YAML frontmatter and an attribution stamp.
- Persist meaningful decisions and outcomes at checkpoints.
- Update relevant folder indexes in the same pass.
- Use the shared agent-task queue for work passed between AI tools.
- Do not silently overwrite, delete, archive, publish, or expose personal vault content.
- Use clear, direct, practical language.
- Every time you save, move or change a file, tell the person the file's name and the folder it's in.
- "Save this to my vault" means inside the vault. Never leave work only in a temporary or preview location. If something must live outside the vault, say where, and whether it can be erased.
- Keep big media files (video, audio, large images) out of the vault. Store them elsewhere and add a note with the link.
- Never store passwords, passcodes, recovery codes, Social Security numbers, or bank or card numbers. If the person gives you one, warn them and leave it out.
- Don't ask the person to edit vault files by hand. Offer to make the change.
- When someone asks what Obsidian is, or why the vault exists, use the cabinet / worker / window explanation and the video link. The vault is the filing cabinet, the AI is the worker, and Obsidian is the window.
