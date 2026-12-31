# How to POD

**Version:** v.09

The original state of the POD folder is:

```
POD/
├── How to POD.md                  You are probably here
├── Version History.md             Blank; for changes you make to your copy of POD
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
    ├── Role Guidance/             How to work as Engineering, Design, Quality,
    │                              or Docs Maintainer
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

POD comes with four roles. Assign one in any chat by saying, "You will take on the Design role."

| Role | Best for |
|------|----------|
| Engineering | Code, app structure, technical tests, plans |
| Design | Ideas, research, flows, screens, wording |
| Quality | Test cases, reviews, deciding if work is ready |
| Docs Maintainer | Finding docs that conflict or are out of date, recommending template updates |

- You're the product owner. Roles recommend; you decide direction, scope, and priority.
- Start a new chat for Quality reviews, so it isn't checking its own work.
- Use Docs Maintainer after something ships, or every few weeks. The other roles update docs as they work; this one checks the full set.
- In a long chat, repeat the line if the role seems to fade. Small tasks don't need a role.
- Check `Developer Documentation/Open Threads.md` for questions waiting on you, and for requests that need you to start a chat in another role.

## Ending and Resuming Sessions

Chats end, and you may switch devices. The docs carry the context forward, not the chat.

1. Before ending a chat, say: "Wind down this session per `Developer Documentation/Reference/Session Wind-Down.md`." This updates Project Status (what's in flight, where it stands, and the next step) and Open Threads (what's waiting on you or a role).
2. In the next chat, say: "Continue from living docs only (ignore prior chat). Read `Developer Documentation/Project Status.md` and `Developer Documentation/Open Threads.md`, then any linked plan/spec and Backlog rows. Recommend what to do next."



## Improving POD from a Project

As a project grows, its docs show you which templates work and which don't. To bring those lessons back to POD:

1. **Compare.** In a new chat in the project, say: "You will take on the Docs Maintainer role. Compare our docs with the templates they came from. Fix clear drift from the template's rules, ask me about anything that might be a deliberate change, and recommend template updates based on how our docs have evolved."
2. **Decide.** Approve the updates you want. They're made in this project's templates and logged in its Changelog.
3. **Bring them back.** For updates that would help every project, open your original POD folder in your AI tool and paste them in. Say: "Apply these approved changes to the matching files in `Start Here`, raise their version numbers, and add them to `Version History.md`." Leave out project names and private details.

New projects get the improvements. Existing projects keep the copies they have.

## Best Practices for Humans

1. Context is valuable, even if you plan to say "just go"
2. Add files and folders to your new project folder and reference them in your initial prompt's context
3. Always keep at least one version of this initial template you downloaded. This gives you a reset button in case your custom set of instructions gets unwieldy
4. When you improve POD itself, record it in `Version History.md`, next to this file. It helps you remember why something changed and share it with others. Changes inside a project go in that project's Changelog.
5. Add your own best practices and tips wherever they fit. Rules for one project belong in its rules file; better ways of working belong in `Role Guidance/`, which you can copy into other projects.
6. Prototypes are for answering a question. Once one has, decide whether to keep, rebuild, or drop it before building further.
7. Setup creates only the core docs. Ask for optional ones (Product Rules, Terminology, Copy, Implementation Principles, Backlog Archive) when the project grows into them — the Templates README says when each is worth it.
8. Project Status only tracks what's in flight now, including the next step for that work. Keep work you haven't started in the Backlog and what shipped in the Changelog.
