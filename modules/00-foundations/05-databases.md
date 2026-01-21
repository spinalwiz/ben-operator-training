# What Databases Are

Almost every useful application needs to store and retrieve data: user accounts, orders, posts, messages, records. Databases are how software organizes and manages this data reliably.

## Why Not Just Use Files?

You could store data in files — and sometimes that's fine. A simple configuration file, a list of settings, a small amount of data.

But files have problems at scale:
- **Speed**: Finding one customer among millions is slow
- **Concurrency**: What if two people update the same file at once?
- **Structure**: Files don't enforce rules about what data looks like
- **Relationships**: How do you connect customers to their orders?

Databases solve these problems. They're specialized software designed to store, organize, and retrieve data quickly and reliably, even with millions of records and hundreds of users accessing them simultaneously.

## The Two Major Types

### Relational Databases (SQL)

These organize data into **tables** — like spreadsheets with rows and columns.

**Example: A Customers Table**

| id | name | email | created_at |
|----|------|-------|------------|
| 1 | Sarah Chen | sarah@email.com | 2024-01-15 |
| 2 | James Wilson | james@email.com | 2024-01-16 |
| 3 | Maria Garcia | maria@email.com | 2024-01-17 |

Each row is a record (one customer). Each column is a field (a piece of information about customers).

**The "relational" part:** Tables can reference each other. An Orders table might have a `customer_id` column that links back to the Customers table. This relationship lets you find all orders for a specific customer.

**SQL (Structured Query Language):** The language used to talk to relational databases. You don't need to write it, but recognizing it helps:

```sql
SELECT name, email FROM customers WHERE id = 1;
```
"Get the name and email from customers where the id equals 1."

**Popular relational databases:** PostgreSQL, MySQL, SQLite, Microsoft SQL Server

### Non-Relational Databases (NoSQL)

These store data more flexibly, often as documents (like JSON) rather than tables.

**Example: A Customer Document**

```json
{
    "id": "1",
    "name": "Sarah Chen",
    "email": "sarah@email.com",
    "addresses": [
        {
            "type": "home",
            "street": "123 Main St",
            "city": "Austin"
        },
        {
            "type": "work",
            "street": "456 Office Blvd",
            "city": "Austin"
        }
    ],
    "preferences": {
        "newsletter": true,
        "theme": "dark"
    }
}
```

Notice how this document can hold nested data (addresses within the customer) more naturally than a flat table would.

**When to use which:**
- **Relational**: When data has clear structure and relationships matter (accounting, inventory, user management)
- **NoSQL**: When data varies widely or needs to scale massively (social media posts, product catalogs, logs)

**Popular NoSQL databases:** MongoDB, Redis, DynamoDB

## Key Database Concepts

### CRUD Operations

Almost everything you do with data falls into four categories:

- **C**reate: Add new records
- **R**ead: Retrieve existing records
- **U**pdate: Change existing records
- **D**elete: Remove records

When you think about any data operation, ask: "Is this a create, read, update, or delete?"

### Primary Keys

Every record needs a unique identifier — something that distinguishes it from all other records. This is the **primary key**, often just called `id`.

Two customers can have the same name, but they can't have the same ID. This is how the database keeps track of specific records.

### Indexes

Databases can search millions of records quickly because of **indexes** — like the index at the back of a book. Instead of reading every page to find "databases," you check the index: "databases, page 42."

Without indexes, every search would scan every record. With indexes, the database jumps straight to matching records.

### Queries

A **query** is a question you ask the database. "Show me all customers who signed up this month." "What's the total value of orders from Texas?"

Queries can be simple (get one record by ID) or complex (calculate averages across millions of records with multiple conditions).

## Why This Matters for Operators

When Claude Code builds something that stores data, you should be able to:

- Understand what type of database makes sense
- Ask about how data is structured
- Recognize when to look at database issues vs. code issues
- Know that data changes are often permanent (be careful with deletions!)

If a bug involves "data not showing up" or "wrong data appearing," the database is often involved. Understanding databases helps you ask the right questions.

## Try It Yourself

Let's design a simple database with Claude Code. Ask:

> "I'm building a simple library system to track books and who has borrowed them. Design a relational database structure for this. What tables do I need? What columns? How do they relate?"

Then try:

> "Explain the difference between SQL and NoSQL databases using the library example. When would each make sense?"

Finally:

> "If I wanted to find all books currently borrowed by a specific person in the library system you designed, what would that query need to do? Walk me through it conceptually."

---

**Next:** [06 - What APIs Are](06-apis.md)
