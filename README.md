# Claude Code Operator Training — Ben's Edition

A self-directed training system for becoming a **Claude Code Operator** — someone who steers AI coding agents to deliver business solutions without writing code themselves.

## What is a Claude Code Operator?

Operators are the bridge between real-world needs and AI capabilities. You don't need to write code — you need to understand enough about how software works to effectively direct Claude Code to build solutions. Think of it like being a film director: you don't operate the camera yourself, but you need to understand cinematography to get the shots you want.

## The Goal

Develop genuine, deep skill as an AI/Claude Code operator. Not chasing a job title — building real capability. Along the way, you'll build things that matter: tools for businesses, non-profits, and charities that need technology solutions but don't have the resources to build them.

Everything you build gets collected in a **course dashboard** — a web app you'll build early on that becomes the living showcase of your growing skills.

## What You'll Need

**A Claude subscription** — Claude Code requires a paid Claude Pro, Team, or Enterprise subscription. [Subscribe here](https://claude.ai/upgrade) if you don't have one yet.

## Getting Set Up

The setup involves installing a few tools on your computer. If any of this feels unfamiliar, that's completely normal — copy this entire README and paste it into [Claude](https://claude.ai) with "Can you help me get set up?" and Claude will walk you through each step.

Here's what you'll need to install:

1. **A GitHub account** — [Create one here](https://github.com/join) if you don't have one
2. **Git** — [Download for Windows](https://git-scm.com/download/windows) | [Download for Mac](https://git-scm.com/download/mac)
3. **VS Code** (a text editor) — [Download here](https://code.visualstudio.com/)
4. **Node.js** (lets you run Claude Code) — [Download LTS version](https://nodejs.org/)
5. **Claude Code** — After installing Node.js, open a terminal and run: `npm install -g @anthropic-ai/claude-code`

Don't worry if you don't know what all of these are yet — you'll learn as you go.

## Once You're Set Up

### 1. Clone this repository (download the training files)

Open a terminal and run:

```bash
git clone <repo-url>
cd claude-operator-training
```

### 2. Open in VS Code

```bash
code .
```

Or open VS Code and use File → Open Folder to select the `claude-operator-training` folder.

### 3. Open the terminal in VS Code

Press `` Ctrl+` `` (backtick) or go to View → Terminal.

### 4. Start Claude Code

In the terminal, run:

```bash
claude
```

### 5. Initialize your training

Once Claude Code is running, just say:

```
init
```

Claude will ask you a few questions to personalize your training experience, then you're ready to begin.

## How This Works

This training system is designed around **learning by doing**. You interact with Claude Code using natural language commands (we call them "affordances"). As you progress, new commands become available.

### Available Commands

At any time, say `help` to see what commands are available to you. Here's what you'll unlock as you progress:

**Starting out:**
- `help` — See available commands
- `status` — Check your progress
- `hint` — Get unstuck

**After initialization:**
- `quiz` — Test your knowledge
- `log` — Record time spent
- `note` — Add personal notes

**As you advance:**
- `create module` — Generate the next learning module
- `start project` — Begin a real project
- `document` — Add to your portfolio
- And more...

## The Learning Path

1. **Foundations** — Understanding how computers, code, and the web work (pre-built module)
2. **Operator Fundamentals** — Prompting, context management, iteration with Claude
3. **Course Dashboard** — Build and deploy your own course management UI (your first real project!)
4. **Reading Code** — Understanding code without writing it
5. **Debugging** — Finding and fixing issues with Claude's help
6. **Project Planning** — Breaking down requirements into actionable steps
7. **Real-World Projects** — Building things that matter for businesses and non-profits
8. **Contributions** — Applying your skills to help organisations that need it

## Your Progress

Everything is tracked in files you can see:

- `config/config.json` — Your personalization settings
- `progress/progress.json` — What you've completed
- `portfolio/` — Your documented work
- `projects/` — Your project files

## Getting Help

- Say `hint` when you're stuck on something
- Say `feedback` to flag something confusing
- Say `share` to send a progress update to Dan

## Philosophy

This training assumes you're an intelligent adult learning a new domain. You don't need hand-holding, but you do need clear explanations and practical exercises. We'll never make you feel bad for not knowing something — everyone starts somewhere.

The goal isn't to turn you into a developer. It's to give you enough technical literacy to effectively direct AI tools to build real solutions for real problems — and then actually go do that.

---

Ready? Open Claude Code and say `init` to begin.
