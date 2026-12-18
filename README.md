# /exposed: see what the internet knows about you, then delete it

A free [Claude Code](https://code.claude.com) skill. Type `/exposed`, give it **your own** name, email, phone and
usernames, and Claude:

1. Searches the open web for you: Google results, people-search / data-broker sites, data breaches, old accounts,
   public photos.
2. Runs open-source OSINT tools on your own handle, email and number:
   [Maigret](https://github.com/soxoj/maigret), [holehe](https://github.com/megadose/holehe) and
   [PhoneInfoga](https://github.com/sundowndev/phoneinfoga). It asks before installing anything.
3. Gives you an exposure report with a score out of 10.
4. Gives you the removal plan: every data broker's opt-out page, Google's "Results about you" form, how to report a
   post that shares your address, and which passwords to change.

## Only run it on yourself

`/exposed` checks the person running it. It refuses to look up anyone else. Looking someone up like this is how
stalking starts.

## Install (one minute)

1. Install [Claude Code](https://code.claude.com).
2. Save `exposed/SKILL.md` as `~/.claude/skills/exposed/SKILL.md`. On Mac or Linux:
   ```bash
   mkdir -p ~/.claude/skills/exposed && curl -o ~/.claude/skills/exposed/SKILL.md https://raw.githubusercontent.com/deonmenezes/exposed-skill/main/exposed/SKILL.md
   ```
   On Windows (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.claude\skills\exposed" | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/deonmenezes/exposed-skill/main/exposed/SKILL.md -OutFile "$HOME\.claude\skills\exposed\SKILL.md"
   ```
3. Open Claude Code and type `/exposed`.

## Good to know

- Your data stays in your chat. The skill never posts, shares or uploads anything.
- The tools are third-party open source with their own licences; holehe checks sites through their sign-up or
  password-reset forms, so a "reset your password" email to your own inbox is possible.
- Data brokers re-list people. Run it again in 3 months.

Made by [@deon_tech](https://www.instagram.com/deon_tech/). Not affiliated with Anthropic or the tool authors.
