# Sample output: a README generated with `readme-craft`

This file shows the kind of structure `readme-craft` produces. It is a worked example, not instructions — everything below is a simulated result for a fictional project called `focus-timer`.

---

```markdown
# focus-timer
A terminal Pomodoro timer for developers who want deep work without leaving the keyboard.

![focus-timer running in a terminal](./docs/focus-timer-demo.gif)

[Try the interactive demo](https://example.com/focus-timer-demo)

## Why this exists
You lose focus switching to a web timer. The tools that stay in your terminal
are either too bare (no session history) or too heavy (daemon + config files).
`focus-timer` gives you a 25/5 cycle you can start with one command, keeps a
local log of your sessions, and never opens a browser.

## Features
- One command to start, pause, and skip: `ft start`, `ft pause`, `ft skip`
- Session history stored locally in `~/.focus-timer`
- Sound and desktop-notification alerts, both optional
- Themes that work in any terminal

## Installation
brew install focus-timer

Requirements:
- macOS or Linux
- Node.js >= 18

## Quick start
ft start          # begins a 25-minute focus block
ft status         # shows remaining time
ft log --week     # shows this week's sessions

## Configuration / usage
Run `ft config` to open the interactive config menu.

| Option | Default | What it does |
|---|---|---|
| focus_minutes | 25 | Length of a focus block |
| break_minutes | 5 | Length of a break |
| notify | true | Send a desktop notification on completion |

## Privacy & compatibility
- All session data stays in `~/.focus-timer`; nothing is uploaded.
- Requires terminal ANSI color support for theming; plain mode works without it.
- On macOS, notifications need Terminal notification permission on first run.

## Feedback & contributing
Found a bug or have a suggestion? Open an issue:
`https://github.com/example/focus-timer/issues`

Pull requests are welcome. For bug reports, please include:
- `focus-timer --version` output
- OS and terminal
- Steps to reproduce

## License
[MIT](LICENSE)
```

---

Notice how each section answers the reader's next question in order:
what it is → see it → why it exists → can I install → how do I use → what if it breaks.
That ordering is the whole method.
