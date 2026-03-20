# Spaced Repetition

This workspace stores topic data for spaced-repetition learning sessions powered by a Cursor agent skill.

## How it works

1. **You explain** a topic in your own words
2. **The agent probes** with follow-up questions to find and fill gaps
3. **Results are stored** with SM-2 scheduling so topics resurface at the right time

## Usage

In any Cursor chat, say:

- `learn <topic>` — start a new learning session
- `review` — review topics that are due
- `list topics` — see your progress dashboard

## File structure

```
topics/          # One JSON file per topic with session history and scheduling
README.md        # This file
```

## Skill location

The agent skill lives at `~/.cursor/skills/spaced-repetition/`.
