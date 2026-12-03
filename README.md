# Bina Storyboard

**Repository description:** A Codex skill for turning scripts into timed, production-ready video storyboards, with visual direction, voiceover, on-screen text, pacing, and seamless loop endings.

Bina Storyboard transforms a supplied video script into a clear, shootable storyboard. It preserves the original language, meaning, tone, and facts while organizing each scene by time, visual action, narration, and screen text.

## What it does

- Breaks a script into continuous time-coded scenes that fit the requested duration.
- Pairs narration with concrete visual actions and concise on-screen text.
- Accounts for speaking pace, pauses, transitions, and emotional beats.
- Extends or revises timing while keeping added narration aligned with the original message.
- Creates loopable openings and endings with matching language, framing, movement, or sound when requested.

## Install

Copy the `bina-storyboard` folder into your Codex skills directory:

```text
~/.codex/skills/bina-storyboard/
```

Then invoke it with `$bina-storyboard` when asking Codex to turn a script into a storyboard.

## Files

- `SKILL.md` — skill instructions
- `agents/openai.yaml` — display name and short description for the skill interface
