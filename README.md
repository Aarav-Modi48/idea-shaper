Idea Shaper

You decide. AI helps you think, then builds what you agreed to.

Ask AI to build your idea and it often fills the gaps itself. Idea Shaper is a skill that keeps those decisions with you.

Status: early version. Expect rough edges, and please report them.

How it works
Talk it through. It listens first, points out weak spots and helps you fix them.
Lock decisions. Only what you say yes to goes into LEDGER.md.
Build in stages. Plan → Skeleton → Features → Polish → Final check.
Stay in control. You approve the plan, and it stops for review after each later stage.
Example

An illustration of the intended style, not a recorded session.

You: It writes replies on X for busy founders, automatically.

Idea Shaper: The risk: a generic reply goes out under your name and people notice. You could approve drafts, or have it only suggest an angle. Which is closer, or what would you change?

You: It drafts, I approve.

Install (Claude Code)

Copy the idea-shaper folder into .claude/skills/ inside your project:

your-project/
└── .claude/
    └── skills/
        └── idea-shaper/
            └── SKILL.md
Use

Start with:

Use the idea-shaper skill. I have an idea: ...
Say	What happens
skip or not sure	The question is saved as open
spec	Your decisions are written up
build (in a new chat, same folder)	It plans, waits for your yes, then builds

The AI creates and updates LEDGER.md itself. You never need to write it.

Good to know
Saving LEDGER.md needs a tool that can edit files.
These are instructions to an AI, so it may not always follow them. Review what it builds.
Feedback

Open an issue and tell me where it confused you, took over or broke.

License

MIT. See LICENSE.
