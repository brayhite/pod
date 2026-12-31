# POD

A Project On Demand, aka POD, is a starter kit of folders, templates, and setup instructions for running a software project with AI coding agents in tools like [Claude Code](https://www.anthropic.com/claude-code) and [Cursor](https://cursor.com).

POD has everything necessary to keep just the right amount of documentation and context needed so that work can seamlessly start, stop, and resume from the same device or another one, so long as you use Github or some other service to make POD folders available anywhere you work.

## What you get

- **A one-time setup that gets you building.** `RUNFIRST.md` has your AI tool play your idea back to you, ask only what matters, set up the docs, and start on the first step in the same chat.
- **Four roles.** Engineering, Design, Quality, and Docs Maintainer guidance you can assign in any chat by saying, "You will take on the Design role."
- **Living docs.** A small set of documents that each answer one question, so none of them go stale:


| Doc              | Answers                                                         |
| ---------------- | --------------------------------------------------------------- |
| Project Status   | What's in flight right now, and what's the next step?           |
| Open Threads     | What questions and requests are waiting, and on whom?           |
| Backlog          | What should we pick up next?                                    |
| Changelog        | What changed, when, and why?                                    |
| Project Overview | What are we building, and for whom?                             |
| Architecture     | What is it built with, and how does it fit together?            |
| QA and Testing   | How do we check that work is done?                              |


- **Optional docs** for when the project grows into them: Product Rules, Terminology, Copy, Implementation Principles, Backlog Archive, and per-feature Implementation Plans and Design Specs.
- **A session wind-down routine** so every chat ends by writing down where things stand and what to do next.



## Repository layout

```
POD/
├── How to POD.md          Human guide: setup, sessions, best practices
├── Version History.md     Blank; for changes you make to your copy of POD
└── Start Here/            Copy this folder to start a new project
    ├── RUNFIRST.md        One-time setup instructions for your AI tool
    ├── Developer Documentation/
    │   ├── README.md      Map of the docs and where things go
    │   ├── Reference/     Stable truth (Overview, QA, Session Wind-Down, ...)
    │   ├── In Progress/   Plans for work being built now
    │   └── Future Work/   Plans for work not started yet
    ├── Templates/         Blank forms for every doc
    ├── Role Guidance/     How to work as Engineering, Design, Quality,
    │                      or Docs Maintainer
    ├── Archive/           Historical docs; ignored unless you ask
    └── Code/              Your project's code
```



## Getting started

1. **Download POD.** Clone this repo, or choose **Code → Download ZIP**.
2. **Make your project folder.** Copy `POD/Start Here` to wherever you keep projects, and name it "New Project" or your preferred project name.
3. **Open that folder** in your AI coding tool.
4. **Run the setup prompt.** Copy it from step 4 of [How to POD](POD/How%20to%20POD.md#getting-started), add your idea, and paste it into a new chat. Your AI tool takes it from there.

## Choosing a rules file

By default, RUNFIRST creates an `AGENTS.md` rules file, a convention shared by many AI coding tools. If your tool reads a different file, such as `CLAUDE.md` for Claude Code, add this to your setup prompt:

> Use `{file name}` as the rules file instead of `AGENTS.md`.

The rest of POD is plain Markdown and works the same way.

## Tips

- **Keep a clean copy of** `Start Here`**.** It's your reset button if a project's setup gets messy.
- **Project Status only tracks what's in flight.** Put "what's next" in the Backlog and "what happened" in the Changelog.
- **Add optional docs when you need them, not up front.** `Templates/README.md` explains when each one is worth creating.
- **Make the files your own.** Your AI tool is told to suggest template changes rather than make them silently, and almost every file has a version number. Record your changes to POD in `POD/Version History.md`.
- **Bring lessons back to POD.** [Improving POD from a Project](POD/How%20to%20POD.md#improving-pod-from-a-project) shows how to turn what a project taught you into better templates.

See [POD/How to POD.md](POD/How%20to%20POD.md) for the full human guide.

## License

POD is dedicated to the public domain under [CC0 1.0](LICENSE). Copy it, change it, and use it in any project, personal or commercial, with no attribution required. If it helps you, a link back is appreciated.