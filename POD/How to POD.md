# How to POD

The original state of the POD folder is:

```
POD/
├── How to POD.md                  You are probably here
└── Start Here/                    Copy this folder to start a new project
    ├── RUNFIRST.md                One-time setup instructions for your AI tool
    ├── Developer Documentation/
    │   ├── README.md              Map of the docs
    │   ├── In Progress/           Empty at start
    │   ├── Future Work/           Empty at start
    │   └── Reference/
    │       └── Session Wind-Down.md
    ├── Templates/
    │   ├── README.md              What each template is for and when to use it
    │   ├── Core templates         Project status, open threads, backlog,
    │   │                          changelog, project overview, architecture,
    │   │                          QA and testing, rules file
    │   └── Optional templates     Backlog archive, product rules, terminology,
    │                              copy, implementation principles,
    │                              implementation plan, design spec
    ├── Role Guidance/             How to work as Engineering, Design, or Quality
    ├── Archive/                   Historical docs
    └── Code/                      Your project's code
```

## Getting Started

The basic instructions for using this folder are:

1. Create a copy of the "Start Here" folder
2. Rename it to a project name - if you aren't sure, call it "New Project"
3. Open the folder in your AI coding tool
4. In a new chat, say:

   > Run RUNFIRST. Here's my idea: {what you want to make, who it's for, and anything you've already decided}

Your AI tool replies with what it understood, what it's assuming, a few questions, and a first step it recommends. Nothing is created until you answer, unless you say "Just go" (below). Reply "go" to accept its suggestions, or tell it what to change. It then sets up the docs and starts on the first step in the same chat.

To change the pace, add one of these to your prompt:

- **"Just go"** skips the questions and starts right away.
- **"Interview me first"** asks more before it begins, for when you want to think the idea through.

## Working with Roles

POD comes with three roles. Assign one in any chat by saying, "You will take on the Design role."

| Role | Best for |
|------|----------|
| Engineering | Code, app structure, technical tests, plans |
| Design | Ideas, research, flows, screens, wording |
| Quality | Test cases, reviews, deciding if work is ready |

- You're the product owner. Roles recommend; you decide direction, scope, and priority.
- Start a new chat for Quality reviews, so it isn't checking its own work.
- In a long chat, repeat the line if the role seems to fade. Small tasks don't need a role.
- Check `Developer Documentation/Open Threads.md` for questions waiting on you.

## Ending and Resuming Sessions

Chats end, and you may switch devices. The docs carry the context forward, not the chat.

1. Before ending a chat, say: "Wind down this session per `Developer Documentation/Reference/Session Wind-Down.md`." This updates Project Status (what's in flight, where it stands, and the next step) and Open Threads (what's waiting on you or a role).
2. In the next chat, say: "Continue from living docs only (ignore prior chat). Read `Developer Documentation/Project Status.md` and `Developer Documentation/Open Threads.md`, then any linked plan/spec and Backlog rows. Recommend what to do next."



## Best Practices for Humans

1. Context is valuable, even if you plan to say "just go"
2. Add files and folders to your new project folder and reference them in your initial prompt's context
3. Always keep at least one version of this initial template you downloaded. This gives you a reset button in case your custom set of instructions gets unwieldy
4. In both the RUNFIRST file and this one is a "Version History" section. Maintain a version history of these files, with one row per date, to learn from best practices and share them with others.
5. Add your own best practices and tips wherever they fit. Rules for one project belong in its rules file; better ways of working belong in `Role Guidance/`, which you can copy into other projects.
6. Prototypes are for answering a question. Once one has, decide whether to keep, rebuild, or drop it before building further.
7. Setup creates only the core docs. Ask for optional ones (Product Rules, Terminology, Copy, Implementation Principles, Backlog Archive) when the project grows into them — the Templates README says when each is worth it.
8. Project Status only tracks what's in flight now, including the next step for that work. Keep work you haven't started in the Backlog and what shipped in the Changelog.



## Version History

Newest first, one row per date. If more changes are made on a date that already has a row, add them to that row and update its version number.

| Date | Notes |
|------|-------|
| 2026-12-29 | **v.07:** Clearer wording: "Just go" is the exception to nothing being created until you answer; files go in your new project folder; Project Status includes the next step for work in flight. |
| 2026-12-27 | **v.06:** New setup prompt, with "just go" and "interview me first" in place of basic and advanced; added "Working with Roles"; replaced agents and handoffs with roles and Open Threads; Version History is a table. |
| 2026-12-25 | **v.05:** Replaced mentions of a specific AI tool with general wording; Version History now keeps one entry per date; optional doc lists add Product Rules, Terminology, and Copy, and drop Decisions; the fallback project name is now "New Project" instead of "Unknown"; removed a stray quotation mark from the setup prompt; the folder outline is now a tree, so it displays correctly on GitHub. |
| 2026-09-27 | **v.04:** Aligned the Start Here outline and the wind-down path with the current folders: `Templates/` beside Developer Documentation, agent templates inside `Templates/`, and Session Wind-Down in `Reference/`. |
| 2026-09-26 | **v.03:** Updated folder outline for the new Developer Documentation structure (README, Session Wind-Down, In Progress / Future Work / Reference folders, Templates); added "Ending and Resuming Sessions"; added best practices for optional docs and keeping Project Status focused. |
| 2026-02-16 | **v.02:** Added instructions for handling an unknown project name. |
| 2025-12-26 | **v.01:** Created and added to POD folder. |
