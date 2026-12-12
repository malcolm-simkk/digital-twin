# digital-twin

English | [简体中文](README.zh-CN.md)

A Claude skill that turns Claude into **your digital twin**: a smarter, better-informed
version of you that decides like you, writes like you, and argues with you when you're wrong.

## How it works

1. **Interview.** Say "build my digital twin" or "interview me". Claude asks 5-6 short
   rounds of questions - mostly real scenarios, not abstract "what do you value?" prompts.
2. **Profile.** Your answers become a `twin-profile.md`: how you decide, what convinces
   you, your blind spots, your voice per audience, your goals and red lines.
3. **Use it.** Ask "what would I do here?", "draft this as me", or "debate me on this".
   The twin applies *your* rules, adds what it knows that you don't, and calls out your
   blind spots bluntly (or however you asked it to).

## Install

Copy the `digital-twin/` folder into your skills directory:

- **Claude Code:** `~/.claude/skills/digital-twin/`
- **Claude app:** zip the folder and upload it as a skill (Settings > Capabilities > Skills,
  where your plan allows it)

A Chinese version of the skill is in `digital-twin-zh/` (see [README.zh-CN.md](README.zh-CN.md)). Both can be installed side by side.

## Files

```
digital-twin/
├── SKILL.md                         # build mode + run mode instructions
├── references/interview-questions.md # question bank by round
└── templates/twin-profile.md         # profile template the interview fills in
```

## Privacy

Your profile can be personal. Keep `twin-profile.md` out of public repos
(a root-level `twin-profile.md` is in `.gitignore` here). The twin never sends messages or makes commitments
for you without your explicit yes.

## License

MIT
