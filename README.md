# Brainpeach skill for Claude

[Čeština](README.cs.md) | **English**

This skill tells Claude how to save, edit, remove and tidy up pages in your company brain in [Brainpeach](https://brainpeach.com). You ask in plain words and do not have to type a command.

The skill is one text file, [SKILL.md](SKILL.md), with the same instructions in Czech and English. It contains no program and no access to your data. Claude reaches your brain only through the MCP connection you set up yourself.

## Do you need it?

**The skill is optional.** Brainpeach works without it. What you always need is the MCP connection.

Install it if:

- you want to say "save this to the brain" or "tidy up the pages about prices" without typing a command,
- your app does not offer the `/brain` command from the Brainpeach server.

Skip it if:

- you are happy with the `/brain` command. In Claude Code it is `/mcp__brainpeach__brain`, and it gives Claude the same steps,
- you only search and read the brain,
- you do not have a Brainpeach account. The skill does nothing on its own.

## What it adds to MCP

| | MCP without the skill | MCP with the skill |
|---|---|---|
| Search, read and save pages | Yes | Yes |
| Claude is told to search first, so that it does not create duplicates | Yes | Yes |
| Claude is told not to invent facts | Yes | Yes |
| Claude is told to ask you before it deletes or merges pages | Yes | Yes |
| Detailed steps for adding, editing, removing and tidying up | Only when you use the `/brain` command | Also when you ask in plain words |
| Change only what you asked for and keep the rest of the page | Only when you use the `/brain` command | Also when you ask in plain words |
| Ask you when your request is unclear | Only when you use the `/brain` command | Also when you ask in plain words |

### Good to know

- The skill is a set of instructions for Claude, not a technical lock. Check what Claude is going to save.
- Claude is told to wait for your confirmation before it deletes or merges pages. It does not have to ask before it adds or edits a page.
- The skill does not check texts for personal data or passwords. Do not ask Claude to save anything that does not belong in the brain.
- A deleted page goes to the trash. You can restore it for 30 days.
- Depending on your plan and settings, a new text is either saved straight away or goes to the curator first. It may then wait for approval in the Inbox in Brainpeach.

## 1. Connect Claude to Brainpeach (MCP)

If Claude is already connected to your brain, go to step 2.

The app is in Czech, so the Czech labels are in brackets.

1. Sign in to [Brainpeach](https://brainpeach.com), or create an account.
2. Open Settings → Connections (**Nastavení → Připojení**).
3. Choose Connect another app (**Připojit další aplikaci**). Check the connection name (**Název připojení**): it is already filled in, and you can change it to one you will recognise, for example "Laptop – Claude Code". Then create the token (**Vytvořit token**).
4. Pick the tab of your app and copy the setup. Your address and token are already filled in. The full token is shown only once.

Treat the token like a password. Do not put it in a chat, an e-mail or a public repository.

### Claude Code

1. Open a terminal in your project folder.
2. Paste the command you copied. It looks like this:

   ```bash
   claude mcp add --transport http brainpeach \
     https://<your-address>/mcp \
     --header "Authorization: Bearer <YOUR_TOKEN>"
   ```

3. Start Claude Code in the same folder and type `/mcp`. You should see `brainpeach` as connected.

### Claude Desktop

You need [Node.js](https://nodejs.org) 18 or newer.

1. In Claude Desktop open Settings → Desktop app → Extensions → Edit Config.
2. Paste the setup you copied into `claude_desktop_config.json` and save the file. If the file already lists other servers, keep them and add `brainpeach` next to them.
3. Quit Claude Desktop completely and start it again.

**Note:** We have not tested these three steps in Claude Desktop yet. They match the steps shown in Brainpeach.

## 2. Install the skill

### Claude Code

1. Download [SKILL.md](SKILL.md) from this repository.
2. Save it here:

   ```
   ~/.claude/skills/brainpeach/SKILL.md
   ```

   Create the `brainpeach` folder if it does not exist. The file name must stay `SKILL.md`.

3. In Claude Code type `/`. You should see `/brainpeach` in the list. If not, type `/reload-skills` or start Claude Code again.

### Claude Desktop

1. Download [SKILL.md](SKILL.md) from this repository.
2. Create a folder called `brainpeach`, put the file in it and compress the folder into a ZIP file.
3. In Claude open Settings → Capabilities and turn on code execution and file creation.
4. Open **Plugins → Add → Upload plugin** and choose the ZIP file. If you see **Customize** instead of Plugins, open **Customize → Skills → + → Create skill → Upload a skill**.
5. Check that the skill is turned on in your list of skills.

If you use Claude through your company, an administrator may have to allow skills first.

**Note:** We have not tested these five steps in Claude Desktop yet, and some of them may look different there. They come from the Claude help pages [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), as of 27 December 2026.

## 3. Try it

Ask Claude, for example:

- "Save to the brain that from January we send invoices on the 5th of each month."
- "In the brain, change the contact for our carrier to dispatch@example.com."
- "Remove the page about our old supplier from the brain."
- "Find pages about prices in the brain that contradict each other."

For the last two, Claude should first show you which pages it means and wait for your answer.

## Something does not work

- **Claude does not see the brain.** Check the MCP connection first. In Claude Code type `/mcp`. The skill cannot work without the connection.
- **Claude Code does not show `/brainpeach`.** Check that the file is in the `brainpeach` folder and is called exactly `SKILL.md`, not `SKILL.md.txt` or `SKILL (1).md`.
- **Claude does not follow the skill.** Mention the brain in your request, or in Claude Code start with `/brainpeach`.
- **The saved text is not on the page.** Look in the Inbox in Brainpeach. It may be waiting for approval.

## Update or remove the skill

- **Update:** download the new SKILL.md and replace the old file. In Claude Desktop, upload a new ZIP file.
- **Remove:** in Claude Code delete the folder `~/.claude/skills/brainpeach`. In Claude Desktop, turn the skill off or delete it in your list of skills. Your brain and the MCP connection stay as they are.
