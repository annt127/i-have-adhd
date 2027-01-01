# Claude Code on a Mac: checklist

Do steps 1 to 9 once, and every new Claude Code session on your Mac starts with the ADHD-friendly style already on. About 5 minutes if Node.js is already installed.

- **Where to type:** the **Terminal** app, unless a step says "in Claude Code". Press `Cmd + Space`, type `Terminal`, press `Enter`.
- **What it covers:** Claude Code on this Mac only. For claude.ai chats, use the "Claude (web app)" section of [INSTALL.md](../../INSTALL.md).

## 1. Before you start

1. [ ] Check Claude Code is there.

   ```bash
   claude --version
   ```

   You should see: a version number. If you see `command not found`, follow the [Mac setup guide](https://code.claude.com/docs/en/terminal-guide#macos-and-linux), then come back.

2. [ ] Check Git is there. Claude Code uses it to download the plugin.

   ```bash
   git --version
   ```

   You should see: a version number. If a pop-up offers to install developer tools instead, click **Install**, then run this again. *(The pop-up is unverified: it was not checked on a Mac.)*

3. [ ] Check Node.js is there. Always-on needs it, and Claude Code does not install it for you.

   ```bash
   node --version
   ```

   You should see: a version number. If you see `command not found`, install it from [nodejs.org](https://nodejs.org/en/download), open a new Terminal window, then run this again.

## 2. Install

4. [ ] Tell Claude Code where the plugin lives.

   ```bash
   claude plugin marketplace add annt127/i-have-adhd
   ```

   You should see: `Successfully added marketplace: i-have-adhd`

5. [ ] Install it.

   ```bash
   claude plugin install i-have-adhd@i-have-adhd
   ```

   You should see: `Successfully installed plugin: i-have-adhd@i-have-adhd (scope: user)`. "User" means every project on this Mac.

These commands use this copy of the project (`annt127`). [INSTALL.md](../../INSTALL.md) uses the original (`ayghri`). Both have the same plugin name, so pick one.

## 3. Check it works

6. [ ] Look for it in your plugin list.

   ```bash
   claude plugin list
   ```

   You should see: `i-have-adhd@i-have-adhd` with `Status:` `enabled`.

7. [ ] Start Claude Code by typing `claude`, then type this in Claude Code:

   ```text
   /i-have-adhd
   ```

   You should see: a short reply saying ADHD mode is on. The exact words vary. Type `exit` to leave.

## 4. Make it always on

How it works: each time a session starts, the plugin looks for one empty file. If the file is there, it loads the rules for you.

8. [ ] Create that file.

   ```bash
   touch ~/.claude/.i-have-adhd-always
   ```

   You should see: nothing. No message means it worked.

9. [ ] Start a new session by typing `claude`, then ask this in Claude Code:

   ```text
   Does your context say "ADHD MODE ACTIVE"? Answer yes or no.
   ```

   You should see: yes. If you see no, repeat steps 3, 6 and 8.

**Setup is finished here.** The rest is for later, if you want it.

## 5. Turn it off

Pick the one that fits.

- [ ] **Just this session.** In Claude Code, type `stop adhd mode`.
  You should see: a one-line confirmation. Always-on brings it back next session, or after `/clear`.

- [ ] **Stop always-on, keep `/i-have-adhd`.**

  ```bash
  rm ~/.claude/.i-have-adhd-always
  ```

  You should see: nothing. New sessions start in the normal style.

- [ ] **Switch the whole plugin off.**

  ```bash
  claude plugin disable i-have-adhd
  ```

  You should see: `Successfully disabled plugin: i-have-adhd (scope: user)`. To undo it, run `claude plugin enable i-have-adhd`.

## 6. Uninstall

1. [ ] Delete the always-on file. Uninstalling leaves it behind.

   ```bash
   rm -f ~/.claude/.i-have-adhd-always
   ```

   You should see: nothing.

2. [ ] Remove the plugin.

   ```bash
   claude plugin uninstall i-have-adhd
   ```

   You should see: `Successfully uninstalled plugin: i-have-adhd (scope: user)`

3. [ ] Remove the download source.

   ```bash
   claude plugin marketplace remove i-have-adhd
   ```

   You should see: `Successfully removed marketplace: i-have-adhd`

## What was checked

| Item | Status |
| --- | --- |
| All `claude plugin` commands, `/i-have-adhd`, always-on, `stop adhd mode` | Run on Claude Code 2.1.358 on Linux, 1 January 2027, and compared with the [official plugin docs](https://code.claude.com/docs/en/plugins/install) |
| Always-on without Node.js | Run: the rules do not load |
| Any step on a Mac | **Unverified** |
| Always-on in the desktop app's **Code** tab | **Unverified.** The docs say local sessions there share plugins with Terminal. Use step 9 to check |
