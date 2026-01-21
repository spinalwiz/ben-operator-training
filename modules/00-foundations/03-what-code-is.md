# What Code Actually Is

You don't need to write code to be an effective Claude Code Operator. But you do need to understand what code *is* so you can read it, discuss it, and recognize when something looks right or wrong.

## Code Is Just Instructions

At its core, code is a set of instructions written in a language that computers can understand. Just like a recipe tells you step by step how to make a cake, code tells a computer step by step how to perform a task.

The difference: cooking instructions are flexible ("add a pinch of salt"), but code must be precise. Computers don't interpret or guess — they follow instructions exactly as written.

## Why So Many Programming Languages?

There are hundreds of programming languages (Python, JavaScript, Java, C++, Ruby, Go, etc.). Why so many?

Each language makes different trade-offs:
- **Python**: Easy to read and write, great for beginners and data work
- **JavaScript**: Runs in web browsers, essential for websites
- **Java**: Runs on almost any computer, popular in big companies
- **C++**: Very fast, used for games and system software

Think of it like human languages: you could say the same thing in English, Spanish, or Japanese. The meaning is similar, but each language has its own grammar, strengths, and cultural context.

**Why this matters for operators:** When Claude Code builds something, it chooses appropriate languages for the task. A website will use JavaScript and HTML. A data processing script might use Python. You don't need to know the languages, but recognizing them helps you understand what you're looking at.

## Reading Code (Not Writing It)

As an operator, you'll often look at code Claude generates. Here are the key concepts you'll encounter:

### Variables: Named Storage Boxes

Variables hold values that can change. Think of them as labeled boxes where you store information.

```javascript
userName = "Sarah"
accountBalance = 1500.00
isLoggedIn = true
```

The name on the left (`userName`) is the label. The value on the right (`"Sarah"`) is what's in the box. Later in the code, when you see `userName`, it means "whatever's in that box."

### Functions: Reusable Actions

Functions are named chunks of code that do something. They're like verbs — actions you can perform.

```python
def calculateTax(amount):
    return amount * 0.08

total = calculateTax(100)  # total will be 8.0
```

`calculateTax` is a function that takes an amount and gives back 8% of it. Once defined, you can use it anywhere without rewriting the calculation.

### Conditions: Making Decisions

Code can make decisions based on conditions — "if this, then that."

```python
if accountBalance > 0:
    print("You have money!")
else:
    print("Account is empty")
```

The computer checks: is `accountBalance` greater than 0? If yes, do the first thing. If no, do the second thing.

### Loops: Repeating Actions

Loops let code do something multiple times without writing it out each time.

```python
for customer in customerList:
    sendEmail(customer)
```

This goes through each customer in the list and sends them an email. If there are 1,000 customers, it sends 1,000 emails — you don't need 1,000 lines of code.

## What "Running" Code Means

When you "run" code:
1. The code files (text) are read by an interpreter or compiler
2. The instructions get translated into operations the CPU can perform
3. The CPU executes those operations one by one
4. Results appear (on screen, in files, over the network, etc.)

If there's an error in the code, the program stops and shows an error message. These messages help developers (and Claude) figure out what went wrong.

## Common Code Patterns You'll See

**Importing/Requiring**: Code often uses other code that's already written.
```python
import pandas  # Now we can use the pandas library
```

**Comments**: Notes for humans, ignored by the computer.
```python
# This calculates the tax rate for California
taxRate = 0.0725
```

**Objects/Data structures**: Ways of organizing related data together.
```javascript
customer = {
    name: "Sarah Chen",
    email: "sarah@example.com",
    accountType: "premium"
}
```

## You Don't Need to Memorize This

The goal isn't to become a programmer. It's to:
- Recognize what you're looking at
- Ask intelligent questions about code
- Spot obvious issues (typos, missing pieces)
- Understand Claude's explanations

When Claude shows you code, you can now ask: "What does this variable hold?" or "What condition triggers this behavior?"

## Try It Yourself

Let's practice reading code with Claude Code. Ask:

> "Show me a simple Python function that takes a person's name and returns a greeting. Explain each line to me."

Then try:

> "Write a simple condition that checks if a customer is a 'premium' member and gives them a 10% discount. Explain how the condition works."

Finally, ask Claude to show you a loop:

> "Show me a loop that goes through a list of 5 numbers and prints each one. Walk me through what happens on each iteration."

Don't worry about understanding every detail. Focus on recognizing the patterns: variables, functions, conditions, loops.

---

**Next:** [04 - How the Internet and Web Work](04-internet-and-web.md)
