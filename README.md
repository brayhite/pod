# POD

A Project On Demand, aka POD, is a starter kit of folders, templates, and setup instructions for running a software project with AI coding agents in tools like [Claude Code](https://www.anthropic.com/claude-code) and [Cursor](https://cursor.com).

POD has everything necessary to keep just the right amount of documentation and context needed so that work can seamlessly start, stop, and resume from the same device or another one, so long as you use Github or some other service to make POD folders available anywhere you work.

## What you get

- **A one-time setup script for your agent.** `RUNFIRST.md` transforms your idea for an app into a set of agents ready to help code, design, QA, and document your progress.
- **Living docs.** A small set of documents that each answer one question, so none of them go stale:


| Doc              | Answers                                                         |
| ---------------- | --------------------------------------------------------------- |
| Project Status   | What's in flight right now, and where each agent left off?      |
| Backlog          | What should we pick up next?                                    |
| Changelog        | What shipped, and when?                                         |
| Project Overview | What are we building, and for whom?                             |
| QA and Testing   | How do we check that work is done?                              |


- **Optional docs** for when the project grows into them: Product Rules, Terminology, Copy, Architecture, Implementation Principles, Backlog Archive, and per-feature Implementation Plans and Design Specs.
- **A session wind-down routine** so every chat ends by writing down where things stand and what to do next.



## Repository layout

```
POD/
├── How to POD.md          Human guide: setup, sessions, best practices
└── Start Here/            Copy this folder to start a new project
    ├── RUNFIRST.md        One-time setup instructions for the agent
    ├── Developer Documentation/
    │   ├── README.md      Map of the docs and where things go
    │   ├── Reference/     Stable truth (Overview, QA, Session Wind-Down, ...)
    │   ├── In Progress/   Plans for work being built now
    │   └── Future Work/   Plans for work not started yet
    ├── Templates/         Blank forms for every doc, agent, and handoff
    ├── Agent Instructions/  One file per agent role (created at setup)
    ├── Agent Handoffs/      One file per pair of agents that trade work
    ├── Archive/           Historical docs; agents ignore it unless asked
    └── Code/              Your project's code
```



## Getting started

1. **Download POD.** Clone this repo, or choose **Code → Download ZIP**.
2. **Make your project folder.** Copy `POD/Start Here` to wherever you keep projects, and name it "New Project" or your preferred project name.
3. **Open that folder** in your AI coding tool.
4. **Run the setup prompt.** Copy it from step 4 of [How to POD](POD/How%20to%20POD.md#getting-started), fill in your project's details, and paste it into a new chat. Your AI tool takes it from there.

## Choosing a rules file

By default, RUNFIRST creates an `AGENTS.md` rules file, a convention shared by many AI coding tools. If your tool reads a different file, such as `CLAUDE.md` for Claude Code, add this to your setup prompt:

> Use `{file name}` as the rules file instead of `AGENTS.md`.

The rest of POD is plain Markdown and works the same way.

## Tips

- **Keep a clean copy of** `Start Here`**.** It's your reset button if a project's setup gets messy.
- **Project Status only tracks what's in flight.** Put "what's next" in the Backlog and "what happened" in the Changelog.
- **Add optional docs when you need them, not up front.** `Templates/README.md` explains when each one is worth creating.
- **Make the files your own.** Agents are told to suggest improvements to their instructions and templates rather than change them silently, and each template has a version line and history so you can track what changed.

See [POD/How to POD.md](POD/How%20to%20POD.md) for the full human guide.

## License

POD is dedicated to the public domain under [CC0 1.0](LICENSE). Copy it, change it, and use it in any project, personal or commercial, with no attribution required. If it helps you, a link back is appreciated.