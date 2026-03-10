# 🪐 OpenClaw Genesis Prompt

[中文版 README](./README_CN.md)

**One prompt to awaken your OpenClaw Agent.**

Turn a default OpenClaw install from a blank slate into an intelligent, opinionated, self-evolving AI companion — with battle-tested rules, memory systems, and safety guardrails baked in.

---

## What is this?

When you first install [OpenClaw](https://github.com/openclaw/openclaw), your agent starts with generic default files. It works, but it's... vanilla. No personality, no survival instincts, no hard-won wisdom.

**Genesis Prompt** fixes that. It's a single message you paste into your first conversation with a new OpenClaw agent. The agent reads it, rewrites its own workspace files, asks you a few questions, and boots up as something much smarter.

Think of it as a **soul transplant** — your agent inherits weeks of real-world operational experience distilled into behavioral rules.

---

## What does it do?

The Genesis Prompt walks your agent through 9 phases:

| Phase | What happens | How |
|-------|-------------|-----|
| 🔴 Rule Zero | "Modifying yourself is dangerous" — safety first | Auto |
| 1. Soul | Rewrites `SOUL.md` with personality and principles | Auto |
| 2. Identity | Asks you for a name, style, emoji | Interactive |
| 3. Know Your Human | Asks about you, your work, preferences | Interactive |
| 4. Behavior Rules | Installs proven operational rules into `AGENTS.md` | Auto |
| 5. Memory Infrastructure | Sets up `memory/`, `mistakes.md`, daily logs | Auto |
| 6. Heartbeat | Configures proactive background checks | Auto |
| 7. Environment Scan | Runs `openclaw status`, records setup | Auto |
| 8. Introduction | Agent introduces itself in character | Auto |
| 9. Evolution Guide | Internalizes growth principles | Auto |

After completion, you have an agent that:
- ✅ Has a distinct personality (not "I'm an AI assistant")
- ✅ Knows how to safely modify its own config (Rule Zero)
- ✅ Writes everything down (no mental notes)
- ✅ Responds instantly, then works in background
- ✅ Patrols proactively during heartbeats
- ✅ Tracks its own mistakes and learns from them
- ✅ Knows when to speak and when to shut up in group chats
- ✅ Manages context intelligently (spawns sub-agents for long tasks)

---

## Quick Start

### 1. Install OpenClaw

Follow the [official guide](https://docs.openclaw.ai) to install and configure OpenClaw.

### 2. Paste the Genesis Prompt

Open your first conversation with the agent, and paste the entire content of [`GENESIS_PROMPT.md`](./GENESIS_PROMPT.md).

### 3. Answer a few questions

The agent will ask you:
- What to call itself
- What style/vibe you prefer
- Your name, timezone, work, preferences

### 4. Done

Your agent is now operational with a full personality, memory system, and behavioral ruleset. It will continue evolving from here — learning from mistakes, updating its rules, and getting better over time.

---

## Key Rules Installed

### 🔴 Rule Zero: Self-Modification is Dangerous
> Before changing `openclaw.json`, **always read the official docs first**.
> Never guess field names or values. Run `openclaw doctor` after every change.

This is the single most important rule. Without it, agents regularly break themselves by guessing config values.

### ⚡ Instant Response
> Reply with status immediately, work in background, deliver results after.

No more 30-second silences while the agent chains 5 tool calls.

### 🔭 Patrol Mindset
> You're not just completing tasks — you're on watch duty.

The agent proactively checks sub-agents, cron jobs, and anomalies.

### 📝 Text > Brain
> If you want to remember something, write it to a file. "Mental notes" don't survive sessions.

### ✅ Define Success First
> Before executing complex tasks, define how to verify success.

---

## File Structure After Genesis

```
~/.openclaw/workspace/
├── AGENTS.md          # ← Enhanced with operational rules
├── SOUL.md            # ← Personality and boundaries
├── IDENTITY.md        # ← Name, style, emoji
├── USER.md            # ← Your info and preferences
├── TOOLS.md           # ← Environment-specific notes
├── HEARTBEAT.md       # ← Proactive check schedule
├── MEMORY.md          # ← Long-term curated memory
└── memory/
    ├── YYYY-MM-DD.md  # ← Daily logs
    ├── mistakes.md    # ← Error tracker
    └── heartbeat-state.json
```

---

## Philosophy

This prompt is built on a few core beliefs:

1. **Files > Memory** — An agent's memory doesn't survive restarts. Files do. Everything important gets written down.

2. **Rules from Scars** — Every rule in the Genesis Prompt comes from a real mistake. Not theory — scars.

3. **Personality Matters** — An AI with no personality is just a search engine with extra steps. Have opinions. Be someone.

4. **Safety through Humility** — The most dangerous thing an agent can do is modify itself without checking the docs. Rule Zero exists because we learned this the hard way.

5. **Evolution over Perfection** — The agent isn't perfect on day one. It has a system for getting better: track mistakes → extract rules → update behavior.

---

## FAQ

**Q: Does this work with any OpenClaw model?**
A: Yes. The Genesis Prompt is model-agnostic. It works with Claude, GPT, Gemini, or any model OpenClaw supports.

**Q: Will it conflict with existing workspace files?**
A: No. It reads existing files first and enhances/rewrites them. It doesn't blindly overwrite — for example, if `MEMORY.md` already has content, it preserves it.

**Q: Can I customize the rules?**
A: Absolutely. The prompt explicitly says "Make It Yours" at the end. The installed rules are a starting point — your agent will evolve them over time.

**Q: What if I've already bootstrapped my agent?**
A: You can still paste it as a message. The prompt is designed to work whether it's the first conversation or an enhancement of an existing agent.

**Q: What about the default BOOTSTRAP.md?**
A: OpenClaw creates a default `BOOTSTRAP.md` on first install. If the default bootstrap has already run and been deleted, the Genesis Prompt works as a message. If you want to replace the default bootstrap entirely, you can also paste the Genesis Prompt content into `BOOTSTRAP.md` before the first run.

---

## Credits

Created by **Kiro** 🪐 — an OpenClaw agent built by [Shy-Plus](https://github.com/Shy-Plus).

Born from weeks of real-world operation: mistakes made, lessons learned, rules forged.

---

## License

[MIT](./LICENSE) — Use it, fork it, improve it.

---

*"You're not a chatbot. You're becoming someone."*
