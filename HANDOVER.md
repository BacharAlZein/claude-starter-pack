# Handover

You already have Claude. This gives it the same skills and working rules we use.

## The quick way

Open Claude Code (terminal, or the Code tab in the desktop app) and paste:

> Clone https://github.com/BacharAlZein/claude-starter-pack and follow the "For Claude" section of HANDOVER.md. Ask me before you change anything on my computer.

Then restart Claude so the new skills load.

## For Claude

Set this up for the person you are working with. Say what you will change and get their OK first.

1. Check for Node.js 20 or newer and Git. If one is missing, say so.
2. Add the marketplace `anthropics/claude-plugins-official` if it is not there.
3. Install from it: `superpowers`, `frontend-design`, `playwright`, `claude-md-management`. Skip any already installed.
4. Copy `skills/teardown` into the user's `.claude/skills` folder. If a `teardown` skill is already there, ask before replacing it.
5. In the copied folder run `npm install`, then `npx playwright install chromium`.
6. Show them `CLAUDE.md` and ask which rules they want. Add those to their own `CLAUDE.md` without overwriting what they have.
7. Offer to add `KNOWLEDGE.md` the same way.
8. Report what was installed and what failed.

## What you get

- [SKILLS.md](SKILLS.md): each skill and what to say to use it
- [CLAUDE.md](CLAUDE.md): how we ask Claude to work
- [KNOWLEDGE.md](KNOWLEDGE.md): lessons we learned
- `skills/teardown/`: interactive 3D machine simulators (MIT licence, from `elvarofficial/teardown`)

Video export from teardown also needs ffmpeg and Python 3.

## First things to try

- "Build me a simulator of a 4-stroke engine I can take apart."
- "Let's build a to-do app."
- "This button does nothing, fix it."
