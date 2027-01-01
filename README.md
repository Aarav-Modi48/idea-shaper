Idea Shaper

Turn a rough idea into something people can try early—and build it with your decisions guiding the way.

Idea Shaper is an AI agent skill for shaping and building apps, websites, tools, games and other projects. It can also help plan things like a café, course or event. It is best suited to ideas that need exploration and decisions, rather than a quick suggestion or one-off task.

How to use it

1.	Add the idea-shaper folder, including SKILL.md, to your AI agent’s skills location. Follow your agent’s instructions for installing or enabling skills.
2.	Start a conversation with the agent and describe your idea. For example: “Use Idea Shaper to help me turn my idea for a neighborhood book-swap app into something people can try.”
3.	React to what it shows you. Correct its assumptions, make choices and tell it what feels right or wrong.
4.	When you’re ready, approve the proposed plan and try the first working version before the rest is built.

If your agent doesn’t support skills, you can provide it with the contents of idea-shaper/SKILL.md as instructions instead. The agent’s ability to build, save files and run checks depends on its environment and permissions.

How it works

1. Shape the idea

Instead of starting with a long interview, the agent shows a brief scene of someone using your idea and asks what’s wrong with it. If it needs more context, it asks about the moment that made you want to create it.

Together, you explore the essential experience, what could make it fail, a bolder possibility and what to leave out. The agent offers sketches and small mock screens where useful. It doesn’t write code during shaping, and only clear choices become decisions.

2. Agree on the promise

When you know who the idea is for and what matters most—or you say to build—the agent proposes what it will make, what’s out, current limitations, files it will touch, and any costs or privacy implications. It waits for your approval before building.

3. Try the first taste

The agent builds the core experience first and lets you try it. It waits for your approval before moving on to the rest.

4. Build and refine

The agent builds the remaining agreed work, checks the experience from a new user’s perspective and fixes issues you find until you accept it. At each stop, it tells you how to try the work, what it checked and what remains uncertain.

New ideas are proposals until you approve them. If an agreed decision needs to change, the agent should explain why, offer choices and record the change before coding.

Picking up where you left off

The skill instructs the agent to create and maintain LEDGER.md from the first decision, recording the project’s stage, decisions, open questions, approved work and progress. If a ledger already exists, the agent uses it to resume or show what’s awaiting approval.

You don’t need to write the ledger yourself. If it’s expected but missing, the agent should ask for a copy or what you remember. Without file access, it keeps the record in the conversation and shows it before you leave.

Guardrails

The skill tells the agent to be honest about what it has and hasn’t tested. It also requires your approval before deleting or overwriting your work, spending money, publishing or contacting real people.

License

MIT. See LICENSE.
