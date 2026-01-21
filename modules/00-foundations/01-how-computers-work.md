# How Computers Actually Work

Computers seem magical, but they're actually quite simple machines doing very basic things incredibly fast. Understanding this helps you understand both their power and their limitations.

## The Two Types of Memory

Your computer has two kinds of memory, and mixing them up causes endless confusion:

### Storage (The Filing Cabinet)

This is your hard drive or SSD. It holds everything permanently — your documents, photos, programs, everything. When you turn off your computer, everything in storage stays safe. Storage is like a filing cabinet: it holds a lot, but finding and retrieving things takes a moment.

**Key characteristic:** Permanent but slower to access.

### Memory/RAM (The Desk)

RAM (Random Access Memory) is your computer's working space — like a desk where you spread out the papers you're actively working on. When you open a program or file, it gets copied from storage into memory so the computer can work with it quickly.

**Key characteristic:** Fast but temporary. When you turn off your computer, RAM gets wiped clean.

**Why this matters for operators:** When a program is "loading," it's copying itself from storage to memory. When you "save" a file, you're copying it from memory back to storage. When your computer "runs out of memory," it means your desk is full — too many programs open at once.

## The CPU: A Very Fast, Very Stupid Worker

The CPU (Central Processing Unit) is the brain of your computer, but "brain" is misleading. It's more like an incredibly fast worker who can only follow very specific instructions.

The CPU can do a few basic things:
- Math (add, subtract, multiply, divide)
- Compare things (is A bigger than B?)
- Move data around (copy this from here to there)
- Make simple decisions (if this, then do that)

That's it. Every complex thing your computer does — playing video, browsing the web, editing photos — is built from billions of these simple operations happening incredibly fast.

**The speed is hard to grasp:** Modern CPUs perform billions of operations per second. A task that would take you years of manual calculation happens in milliseconds.

**Why this matters for operators:** When you ask Claude Code to do something, you're ultimately creating instructions for this simple worker. The art of working with AI is translating what you want (a business outcome) into instructions the computer can follow (specific operations on data).

## How They Work Together

Here's what happens when you open a document:

1. You double-click the file
2. The operating system finds the file in **storage**
3. The file gets copied into **memory** (RAM)
4. The **CPU** processes your viewing/editing requests
5. Changes happen in memory (fast!)
6. When you save, changes get written back to **storage**

If your computer crashes before you save, changes in memory are lost because RAM is temporary. The file in storage remains as it was when you last saved.

## Programs Are Just Files

This surprises many people: programs (applications) are just files stored on your computer. When you "install" software, you're copying files to your storage. When you "run" a program, those files get loaded into memory so the CPU can execute them.

This is why you can:
- Copy a program to another computer
- Delete a program by removing its files
- Have multiple versions of the same program

**Why this matters for operators:** When Claude Code builds something for you, it's creating files. A website is files. An application is files. A database is files. Understanding that everything is files helps demystify software development.

## Try It Yourself

Let's explore this with Claude Code. In your Claude Code session, ask:

> "When I open Microsoft Word, what's actually happening on my computer? Walk me through it step by step in terms of storage, memory, and CPU."

Then try:

> "Why does my computer get slower when I have lots of browser tabs open? Explain it in terms of what's happening with memory and CPU."

Compare Claude's explanations to what you learned in this section. Does it match up? Is there anything that surprises you or that you'd like clarified?

---

**Next:** [02 - Files, Folders, and Paths](02-files-folders-paths.md)
