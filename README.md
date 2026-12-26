# Hinge Dating Wingman

A Claude skill that helps you figure out what to say on Hinge, in a way that still sounds like you.

It works from text or screenshots, so you can use it for other dating apps too. It only writes drafts. You decide what gets sent.

## What it does

| Mode | Say something like |
| --- | --- |
| **Opener** | "Give me openers for this profile" |
| **Reply** | "What do I say back to this?" |
| **Restart** | "This chat died on Tuesday, help" |
| **Invite** | "How do I ask them to get coffee?" |
| **Profile review** | "Which line on my profile is weakest?" |

## Example

Their profile says: *"Undefeated at mini golf."*

- **Curious:** "Undefeated over how many games? I need the full record."
- **Playful:** "Bold claim from someone who hasn't faced a windmill under pressure."

There is a third angle, common ground, which only appears when you have a real link to the detail. More samples are in [examples.md](examples.md).

## How it works

```mermaid
flowchart LR
    A[Profile or chat] --> B[Pick a mode]
    B --> C[Load your voice card]
    C --> D[Write drafts]
    D --> E{Scores 4 of 4?}
    E -- No --> D
    E -- Yes --> F[You edit and send]
```

Each draft is checked on four things: it's specific, easy to answer, true, and sounds like you.

## Install

```sh
git clone https://github.com/aneeshatkuri/hinge-dating-wingman.git ~/.claude/skills/hinge-dating-wingman
```

Start a new Claude Code session and type `/hinge-dating-wingman`, or just describe what you need.

## Teach it your voice

```sh
cd ~/.claude/skills/hinge-dating-wingman
cp voice-card.template.md voice-card.md
```

Fill in what you like. Git ignores `voice-card.md`, so it won't be committed by accident.

## Privacy and limits

- Crop out names, photos and contact details before you share a screenshot.
- It won't make up facts about you, pressure anyone, or keep messaging someone who isn't interested.
- It never touches your dating accounts.
- This is a personal project. It is not affiliated with Hinge.
