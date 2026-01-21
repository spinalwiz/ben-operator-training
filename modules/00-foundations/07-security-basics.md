# Security Basics

Security isn't optional — it's fundamental to building anything that handles real data. As an operator, you need to recognize security concerns and know what questions to ask, even if you're not implementing the security yourself.

## The Core Principle: Trust Nothing

The fundamental rule of security: **never trust input from outside your control**.

- Don't trust data from users (they might send malicious input)
- Don't trust data from other systems (they might be compromised)
- Don't trust URLs or links (they might lead somewhere dangerous)
- Don't assume anyone is who they claim to be (verify everything)

This sounds paranoid, but it's necessary. Attackers actively look for software that trusts the wrong things.

## Common Vulnerabilities

Here are the most frequent ways software gets compromised:

### SQL Injection

When user input gets treated as database commands.

**The problem:**
```
User enters: admin'; DROP TABLE users;--
```

If the code blindly puts this in a database query, it could delete all user data.

**The fix:** Never put user input directly into queries. Use "parameterized queries" that keep data separate from commands.

**What to ask Claude:** "Is this query parameterized?" or "Are we safe from SQL injection?"

### Cross-Site Scripting (XSS)

When malicious code gets inserted into web pages and runs in other users' browsers.

**The problem:**
```
User enters as their name: <script>stealCookies()</script>
```

If the website displays this name without sanitizing it, the script runs in anyone who views it.

**The fix:** Always "escape" or "sanitize" user input before displaying it on pages.

**What to ask Claude:** "Are we sanitizing user input before displaying it?"

### Broken Authentication

When the login system can be bypassed or fooled.

**The problem:** Weak passwords, sessions that don't expire, credentials sent insecurely.

**The fix:** Strong password requirements, proper session management, HTTPS everywhere.

### Sensitive Data Exposure

When private information is visible to people who shouldn't see it.

**The problem:** Passwords stored in plain text, API keys in public code, personal data unencrypted.

**The fix:** Encrypt sensitive data, keep secrets out of code, limit who can access what.

## Authentication vs. Authorization

These sound similar but are different:

**Authentication:** Proving who you are.
"I am Sarah Chen. Here's my password to prove it."

**Authorization:** Proving you're allowed to do something.
"Sarah is logged in. Can she access the admin panel?"

Both are necessary. Authentication without authorization means anyone logged in can do anything. Authorization without authentication means no way to identify users.

## HTTPS: Why It Matters

When you see `https://` (vs `http://`), the connection is encrypted.

Without encryption, anyone between you and the server (your WiFi, your ISP, the coffee shop) can read everything you send and receive — passwords, credit cards, private messages.

**Rule:** Any site handling sensitive data must use HTTPS. Period.

**What to ask Claude:** "Is this using HTTPS?" or "Are we encrypting sensitive data in transit?"

## Environment Variables and Secrets

Secrets (API keys, database passwords, encryption keys) should never be in code.

**Wrong:**
```python
database_password = "supersecret123"
```

If this code gets shared or exposed, everyone sees the password.

**Right:**
```python
database_password = os.environ.get("DATABASE_PASSWORD")
```

This reads the password from the environment — a separate configuration not in the code.

**Common pattern:** Store secrets in a `.env` file locally, and use proper secret management in production.

**What to ask Claude:** "Where are we storing secrets?" and "Is this `.env` file in `.gitignore`?"

## The Principle of Least Privilege

Give users and systems only the access they actually need, nothing more.

- A read-only user shouldn't have write access
- A billing system shouldn't access customer service data
- An intern account shouldn't have admin privileges

If something gets compromised, limiting its privileges limits the damage.

## Questions to Ask About Security

When Claude builds something that handles data, consider asking:

1. **Input validation:** "How are we validating user input?"
2. **Authentication:** "How do users prove who they are?"
3. **Authorization:** "How do we control who can do what?"
4. **Data protection:** "How is sensitive data stored and transmitted?"
5. **Secrets management:** "Where do passwords and API keys live?"
6. **Error handling:** "Do error messages reveal sensitive information?"

You don't need to implement security yourself, but raising these questions ensures Claude addresses them.

## Security Is a Process

No system is ever 100% secure. Security is about:
- Reducing risk
- Making attacks harder and less rewarding
- Detecting problems quickly
- Having plans for when things go wrong

Perfect security doesn't exist. Good enough security — appropriate to what you're protecting — is the goal.

## Try It Yourself

Let's think through security with Claude Code. Ask:

> "If I'm building a simple user registration system, what are the main security concerns? List them in order of importance."

Then try:

> "Explain how SQL injection actually works. Show me a vulnerable example and then the safe version. Help me understand why the fix works."

Finally:

> "I have an API key for a weather service. Where should I store it in my project so it doesn't get accidentally shared? Walk me through the secure approach."

---

**Next:** [08 - How Software Projects Are Structured](08-project-structure.md)
