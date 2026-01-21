# Exercise 03: Reading Code

This exercise helps you practice recognizing code patterns without needing to write anything.

## Part 1: Identify the Pattern

Look at each code snippet and identify what pattern it uses (variable, function, condition, or loop):

**Snippet A:**
```python
userName = "Maria"
```

**Snippet B:**
```python
if balance > 0:
    print("Funds available")
```

**Snippet C:**
```python
for item in shoppingCart:
    calculatePrice(item)
```

**Snippet D:**
```python
def greetUser(name):
    return "Hello, " + name
```

Ask Claude:

> "I identified these as: A=variable, B=condition, C=loop, D=function. Am I correct? Explain each one briefly."

## Part 2: Trace the Code

Ask Claude to walk you through this code step by step:

```python
customers = ["Alice", "Bob", "Carol"]
count = 0

for customer in customers:
    count = count + 1
    print("Processing: " + customer)

print("Total customers: " + str(count))
```

> "Walk me through this code line by line. What happens at each step? What's the final output?"

## Part 3: Spot the Issue

Ask Claude to show you code with a bug, then try to spot it:

> "Show me a simple Python function that's supposed to add two numbers together, but has a small mistake. Let me try to find the bug before you explain it."

After you try to find it:

> "Was I right? Explain the bug and how to fix it."

## Part 4: Real Code Reading

Let's look at real code from this project:

> "Show me the contents of progress/progress.json and explain what each field tracks. How would the data change as I progress through the training?"

---

## Checkpoint

After completing this exercise, you should:
- Recognize variables, functions, conditions, and loops
- Trace through simple code to understand what it does
- Not be intimidated by looking at code

**When you're done,** continue to the next section of the module.
