# Exercise 04: Design Challenge

This exercise puts together everything you've learned. You'll design a simple system with Claude's help.

## The Scenario

A small legal firm wants to track:
- Their clients (name, contact info, case status)
- The documents for each case
- Billable hours for each case

They currently use spreadsheets and it's becoming unmanageable.

## Part 1: Database Design

Ask Claude:

> "I need to design a database for a legal firm that tracks clients, their cases, documents for each case, and billable hours. What tables do I need? What columns should each table have? How do they relate to each other?"

**Reflection:** Does the design make sense? Can you see how you'd find "all documents for client X" or "total hours billed this month"?

## Part 2: Security Considerations

Ask Claude:

> "For this legal firm database, what security concerns should we address? Client information is confidential. What questions should I ask about how this system will be protected?"

**Reflection:** Did Claude mention authentication? Encryption? Access controls?

## Part 3: API Planning

Ask Claude:

> "If we built a web application for this legal firm, what API endpoints would we need? Don't write code, just list the operations and what data they'd send and receive."

**Reflection:** Can you see the CRUD pattern? (Create, Read, Update, Delete operations for each type of data)

## Part 4: Project Structure

Ask Claude:

> "If this legal firm application was a web project, suggest a folder structure. Where would the database code live? The API code? The user interface? Configuration?"

**Reflection:** Does the structure follow patterns from the module? Can you imagine where different pieces would go?

## Part 5: Questions for the Client

Based on everything you've thought through, ask Claude:

> "What questions should I ask the legal firm before building this? What decisions do they need to make that would affect the design?"

**Reflection:** Being an operator means knowing what questions to ask, not just how to build things.

---

## Checkpoint

After completing this exercise, you should:
- Be able to think through a system's components
- Know what questions to ask when planning a project
- See how databases, APIs, security, and structure fit together

**Congratulations!** You've completed all the exercises in the Foundations module.

**Ready for the quiz?** Say `quiz` to test your knowledge.
