# Easy mode for Claude

**Makes Claude simpler to use, for beginners and for anyone on the go.**

Claude can do a lot, but its replies can be long and full of technical words. Easy mode is a skill (a set of instructions Claude follows) that changes how it talks to you:

- **Plain words.** The answer comes first, without the jargon.
- **Pictures when they help**, if your version of Claude can make them.
- **You know where you are.** Longer jobs say "Step 2 of 3".
- **Two or three choices** at the end, so you never have to work out what to ask next.
- **Say "I'm lost"** at any time, and Claude says it again more simply.
- **It checks first.** Claude is told to wait for a clear yes before it spends money, sends, shares or deletes anything.

## What it looks like

You say:

> my phone keeps saying storage full i dont really know what that means

With easy mode on, a test reply went like this (shortened):

> It means your iPhone has run out of room for new photos, apps and messages. Nothing is broken, and you don't need to delete anything yet.
>
> Let's see what's filling it up. Looking won't change anything:
>
> 1. Open **Settings** (the grey cog).
> 2. Tap **General**.
> 3. Tap **iPhone Storage**.
>
> What's at the top of your list?
>
> 1. Photos
> 2. Messages or WhatsApp
> 3. Something else

## Add it to Claude

1. **[Download easy-mode.zip](https://github.com/YouKnowThatSite/easy-mode/raw/main/easy-mode.zip)**. You don't need to open it.
2. In Claude, open **Customize**, then **Skills**. If you don't see that, look for **Plugins**.
3. Choose **Add** or **+**, then **Upload a skill**, and pick the file you downloaded.

The names of these buttons change from time to time. Claude's own guide has the latest steps: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Some plans or workplaces may not let you add your own skills.

**Using Claude Code?** Copy the `easy-mode` folder into `~/.claude/skills/`.

## Use it

- Say **"easy mode"** to turn it on. It stays on for that chat.
- Say **"I'm lost"** if something doesn't make sense.
- Say **"normal mode"** to turn it off.

## Good to know

- This is an early version. It has only been tried on a few questions, so please report anything confusing under **Issues**.
- It changes how Claude talks. It can't change how the Claude app looks.
- Claude can still make mistakes. Check anything important, such as health, money or legal questions, with someone you trust.
- The whole skill is one readable file: [`easy-mode/SKILL.md`](easy-mode/SKILL.md). It contains instructions only. It runs no programs and collects nothing.

## Licence

MIT. You can use, change and share it, as long as you keep the licence notice. See [LICENSE](LICENSE).

Made by YouKnowThatSite. This is an independent project, not made or endorsed by Anthropic. Claude is a trademark of Anthropic.
