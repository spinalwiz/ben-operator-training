# Files, Folders, and Paths

Every piece of software works with files. Understanding how files are organized and located is fundamental to working with Claude Code.

## The Filesystem Hierarchy

Your computer organizes files in a tree structure — folders within folders within folders. At the top is the "root" (the base of the tree), and everything branches down from there.

**On Windows**, the root is usually `C:\` (your main drive).
**On Mac**, the root is `/` (just a forward slash).

From the root, you have folders like:
- `Users` (where people's personal files live)
- `Program Files` (where applications are installed)
- `Windows` or `System` (operating system files)

Each user has their own folder, and within that, common folders like Documents, Downloads, Desktop.

## Paths: The Address of a File

A **path** is the complete address of a file — exactly where it lives on your computer.

**Windows example:**
```
C:\Users\Sarah\Documents\Reports\quarterly-summary.docx
```

**Mac example:**
```
/Users/Sarah/Documents/Reports/quarterly-summary.docx
```

Reading a path left to right tells you the journey to the file:
- Start at the root (`C:\` or `/`)
- Go into the `Users` folder
- Go into `Sarah` (the user's folder)
- Go into `Documents`
- Go into `Reports`
- There's the file: `quarterly-summary.docx`

**Why this matters for operators:** When Claude Code creates files or reads them, it uses paths. When something "can't find" a file, usually the path is wrong. Understanding paths helps you debug these common issues.

## Absolute vs. Relative Paths

**Absolute paths** start from the root and give the complete address:
```
C:\Users\Sarah\Documents\Reports\quarterly-summary.docx
```

**Relative paths** describe location from where you currently are:
```
Reports/quarterly-summary.docx
```

If you're "in" the Documents folder, the relative path tells you: "go into Reports, find quarterly-summary.docx."

**The current directory:** When working in a terminal or with code, there's always a "current directory" — where you are right now. Relative paths are relative to this location.

**Special shortcuts:**
- `.` means "current directory"
- `..` means "go up one level" (parent directory)
- `~` (Mac/Linux) means "home directory"

So `../Photos/vacation.jpg` means "go up one folder, then into Photos, find vacation.jpg."

## File Extensions

The part after the final dot in a filename is the **extension**. It tells you (and your computer) what type of file it is:

| Extension | Type |
|-----------|------|
| `.txt` | Plain text |
| `.doc`, `.docx` | Word document |
| `.pdf` | PDF document |
| `.jpg`, `.png` | Images |
| `.html` | Web page |
| `.js` | JavaScript code |
| `.py` | Python code |
| `.json` | Data format |
| `.csv` | Spreadsheet data |

**Hidden extensions:** Windows often hides extensions by default, which can be confusing. A file that looks like "report" might actually be "report.docx" — you just can't see the extension.

**Why this matters for operators:** Different file types serve different purposes. When Claude Code creates files, the extension tells you what kind of file it made. When something "doesn't work," sometimes it's because the wrong file type was used.

## Common Folder Patterns in Projects

When you look at a software project (which you'll do a lot as an operator), you'll see common folder structures:

```
my-project/
├── src/           # Source code lives here
├── docs/          # Documentation
├── tests/         # Test files
├── config/        # Configuration files
├── data/          # Data files
└── README.md      # Project description
```

The `src` (source) folder contains the actual code. `docs` has documentation. `tests` has files that verify the code works correctly.

This structure isn't required — it's a convention that makes projects easier to navigate.

## Hidden Files and Folders

Files and folders starting with a dot (like `.gitignore` or `.config`) are **hidden** by default. They typically contain configuration or system information.

You won't see them in a regular file browser, but they're there. Claude Code can see and create them.

**Common hidden files/folders:**
- `.git/` — Version control information
- `.env` — Environment variables (often contains secrets!)
- `.gitignore` — Tells Git which files to ignore
- `.vscode/` — VS Code settings

## Try It Yourself

Let's explore paths with Claude Code. In your Claude Code session, try:

> "Show me the path to the current folder we're working in."

Then:

> "List all the files and folders in this project. Explain what each file's extension tells you about what kind of file it is."

And:

> "What's the difference between the path `./modules/00-foundations/README.md` and just `modules/00-foundations/README.md`?"

Explore the folder structure of this training project. Can you trace the path from the root to any file?

---

**Next:** [03 - What Code Actually Is](03-what-code-is.md)
