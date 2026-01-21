# How Software Projects Are Structured

When you look at a software project, you'll see a bunch of folders and files with unfamiliar names. Understanding common patterns helps you navigate any project — and helps you communicate with Claude about where things should go.

## Why Structure Matters

Imagine a kitchen where pots are stored with the cereal, utensils are in the bathroom, and spices are in seven different places. You could technically cook in this kitchen, but finding anything would be a nightmare.

Software projects face the same problem. Without organization:
- You can't find what you need
- Multiple people working together create chaos
- Small changes break unrelated things
- New team members take forever to get oriented

Good structure makes projects maintainable and understandable.

## The Anatomy of a Typical Project

Here's a structure you'll see variations of in many projects:

```
my-project/
├── README.md           # Project description and instructions
├── package.json        # Project configuration and dependencies
├── .gitignore          # Files Git should ignore
├── .env                # Environment variables (secrets)
├── .env.example        # Template for environment variables
│
├── src/                # Source code (the actual application)
│   ├── index.js        # Entry point (where the program starts)
│   ├── components/     # Reusable UI pieces
│   ├── pages/          # Different screens/pages
│   ├── utils/          # Helper functions
│   └── services/       # Code that talks to APIs/databases
│
├── tests/              # Test files
│   └── ...
│
├── docs/               # Documentation
│   └── ...
│
├── config/             # Configuration files
│   └── ...
│
└── public/             # Static files (images, fonts, etc.)
    └── ...
```

Not every project has all of these, and names vary, but these patterns repeat constantly.

## Key Files You'll Encounter

### README.md

The project's front page. Should contain:
- What the project is
- How to set it up
- How to run it
- How to contribute

**Always read the README first** when exploring a new project.

### package.json (JavaScript) / requirements.txt (Python) / Gemfile (Ruby)

These list **dependencies** — other software the project needs to work. Instead of including all that code, projects just list "we need library X version 2.0" and a tool downloads it.

**package.json example:**
```json
{
  "name": "my-project",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0",
    "react": "^18.0.0"
  }
}
```

This project needs Express and React to run. Running `npm install` downloads them.

### .gitignore

Lists files Git should not track. Common entries:
- `node_modules/` — downloaded dependencies (huge, don't need to share)
- `.env` — secrets (never share these!)
- `*.log` — log files (usually not needed)

### .env

Environment variables — configuration that changes between environments (development vs production) and secrets (API keys, passwords).

**Never commit this file to Git.** Include a `.env.example` showing what variables are needed without actual values.

### Configuration Files

Files like `.eslintrc`, `tsconfig.json`, `webpack.config.js` configure various tools. You'll recognize them by their names matching tools (eslint, typescript, webpack).

## Source Code Organization

The `src/` folder holds the actual application code. Common patterns:

### By Type

Group files by what they are:
```
src/
├── components/     # UI components
├── services/       # API calls
├── utils/          # Helper functions
└── styles/         # CSS files
```

### By Feature

Group files by what feature they serve:
```
src/
├── auth/           # Login, signup, password reset
├── dashboard/      # Dashboard page and components
├── settings/       # Settings page and logic
└── shared/         # Stuff used everywhere
```

Both approaches work. The key is consistency.

## Version Control: Git

**Git** is software that tracks changes to your code over time. Think of it as "track changes" for code, but much more powerful.

Key concepts:

**Repository (repo):** A project tracked by Git. All the files plus the complete history of changes.

**Commit:** A snapshot of your project at a point in time. Like saving a version with a description of what changed.

**Branch:** A parallel version of the code. Make changes in a branch without affecting the main code until you're ready.

**Merge:** Combining changes from one branch into another.

**Pull/Push:** Getting changes from (pull) or sending changes to (push) a remote repository like GitHub.

**GitHub:** A website that hosts Git repositories. Not the same as Git itself, but widely used.

As an operator, you'll use basic Git commands:
- `git status` — see what's changed
- `git add` — mark files to include in next commit
- `git commit` — save a snapshot
- `git push` — send to GitHub
- `git pull` — get updates from GitHub

The `sync` command in this training wraps these for you.

## Understanding a New Project

When you encounter an unfamiliar project:

1. **Read the README** — Get the big picture
2. **Look at the file structure** — What folders exist?
3. **Check package.json or similar** — What dependencies are used?
4. **Find the entry point** — Where does the program start?
5. **Explore from there** — Follow the code's flow

You don't need to understand everything. Understanding the structure helps you ask better questions and find relevant files.

## Try It Yourself

Let's explore project structure with Claude Code. First, ask:

> "Show me the structure of this training project. Explain what each folder is for."

Then try:

> "Look at the progress/progress.json file. What does its structure tell you about how progress is tracked?"

Finally:

> "If I wanted to add a new feature that tracks the learner's mood (happy, focused, frustrated), where in the project structure should that data live? Explain your reasoning."

---

## You've Completed the Foundations Module!

Congratulations! You now have a mental model of:
- How computers work (memory, storage, CPU)
- How files are organized (paths, extensions)
- What code is (instructions, variables, functions, loops)
- How the web works (clients, servers, HTTP)
- What databases do (store and retrieve data)
- How APIs connect systems (requests and responses)
- Security fundamentals (what to watch for)
- Project structure (where things belong)

You don't need to be an expert in any of these. You need enough understanding to communicate with Claude effectively — and you now have that.

**Ready to test your knowledge?**

Say `quiz` to take the foundations assessment. You need 70% to advance to the next phase: Operator Fundamentals.

Good luck!
