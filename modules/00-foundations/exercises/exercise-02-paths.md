# Exercise 02: Working with Paths

This exercise builds your intuition for file paths — one of the most common sources of "it's not working" errors.

## Part 1: Finding Your Way

Ask Claude Code:

> "What's the full path to the CLAUDE.md file in this project?"

Then ask:

> "What's the relative path from the modules/00-foundations folder to that same CLAUDE.md file?"

**Reflection:** Can you trace both paths? The absolute one starts from the root. The relative one uses `..` to go up levels.

## Part 2: Path Prediction

Before asking Claude, try to predict the answers:

1. If you're in the `modules/00-foundations/exercises` folder, what path would take you to `progress/progress.json`?

2. What's the parent folder of `config/config.template.json`?

3. If a file path is `/Users/someone/projects/app/src/index.js`, what's the file name? What's its extension? What folder is it directly inside?

Now ask Claude to verify:

> "I think the relative path from modules/00-foundations/exercises to progress/progress.json is `../../../progress/progress.json`. Am I right? Explain why."

## Part 3: Common Mistakes

Ask Claude:

> "Show me three common path mistakes that cause 'file not found' errors, and how to fix each one."

**Reflection:** Have you encountered any of these issues before (maybe without realizing it)?

## Part 4: Create a Path Map

Ask Claude:

> "Create a visual map of this project's folder structure showing the paths from the root to each important file."

Save this map somewhere — it's useful reference material.

---

## Checkpoint

After completing this exercise, you should:
- Understand the difference between absolute and relative paths
- Be able to trace paths through a folder structure
- Recognize common path-related errors

**When you're done,** continue to the next section of the module.
