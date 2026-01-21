# How the Internet and Web Work

The internet is probably the technology you use most, yet its workings remain mysterious to most people. Understanding how it actually functions will help you work with web-based projects — which is most software today.

## Clients and Servers

The internet is built on a simple idea: **clients** make requests, **servers** respond.

**Your browser is a client.** When you type a web address and press Enter, your browser sends a request: "Give me the webpage at this address."

**A server is a computer that waits for requests.** When it receives your request, it finds the requested page and sends it back to your browser.

It's like calling a restaurant for delivery:
- You (client) call and request food
- The restaurant (server) prepares it and delivers it
- You receive the food and enjoy it

This request-response pattern is fundamental to how the web works.

## URLs: How We Address Things

A URL (Uniform Resource Locator) is an address for something on the internet. Let's break one down:

```
https://www.example.com:443/products/shoes?color=red&size=10#reviews
```

| Part | What It Is | Example |
|------|------------|---------|
| Protocol | How to communicate | `https` (secure) or `http` |
| Domain | Which server | `www.example.com` |
| Port | Which door on the server | `443` (often hidden) |
| Path | Which page/resource | `/products/shoes` |
| Query | Extra information | `?color=red&size=10` |
| Fragment | Where on the page | `#reviews` |

**Most URLs are simpler:**
```
https://google.com/search?q=cats
```
Protocol (`https`), domain (`google.com`), path (`/search`), query (`?q=cats` — searching for "cats").

**Why this matters for operators:** When something "isn't working" on a website, the URL often gives you clues. Wrong domain? Page doesn't exist (path issue)? Query parameters missing or wrong?

## What a Webpage Actually Is

When your browser receives a webpage, it gets three types of files:

### HTML: The Structure
HTML (HyperText Markup Language) is the skeleton — what content exists and how it's organized.

```html
<h1>Welcome to Our Store</h1>
<p>We sell the best products.</p>
<button>Shop Now</button>
```

Tags like `<h1>` and `<p>` tell the browser: "this is a heading," "this is a paragraph," "this is a button."

### CSS: The Appearance
CSS (Cascading Style Sheets) controls how things look — colors, sizes, spacing, fonts.

```css
h1 {
    color: blue;
    font-size: 24px;
}
```

This says: "Make all `<h1>` headings blue and 24 pixels tall."

### JavaScript: The Behavior
JavaScript makes pages interactive — what happens when you click buttons, submit forms, or scroll.

```javascript
button.addEventListener('click', function() {
    alert('You clicked the button!');
});
```

This says: "When someone clicks the button, show a popup message."

**Together:** HTML provides the content, CSS makes it look good, JavaScript makes it do things.

## What Happens When You Visit a Website

1. **You type `www.example.com`** and press Enter
2. **Your browser asks the DNS** (Domain Name System) to translate the name to an IP address (like a phone number for the server)
3. **Your browser sends a request** to that IP address: "Give me your homepage"
4. **The server receives the request**, finds the homepage files
5. **The server sends back** HTML, CSS, JavaScript, and any images
6. **Your browser receives** all these files
7. **Your browser renders** them — assembles everything into the page you see
8. **JavaScript runs** to make things interactive

This all happens in about a second for most sites.

## Browser Developer Tools

Your browser has built-in tools for seeing what's happening behind the scenes. This is incredibly useful for operators.

**To open:** Right-click on any webpage and select "Inspect" (or press F12).

You'll see tabs like:
- **Elements**: The HTML structure of the page
- **Console**: Messages and errors (JavaScript talks to you here)
- **Network**: Every request your browser makes (useful for debugging)
- **Sources**: The actual files (HTML, CSS, JS)

**Why this matters for operators:** When Claude builds a website and something doesn't work, developer tools help you see what's actually happening versus what should happen.

## HTTP Status Codes

When a server responds, it includes a status code — a number that says how the request went:

| Code | Meaning |
|------|---------|
| 200 | OK — everything worked |
| 301/302 | Redirect — go to a different URL |
| 400 | Bad request — you asked wrong |
| 401 | Unauthorized — need to log in |
| 403 | Forbidden — not allowed |
| 404 | Not found — page doesn't exist |
| 500 | Server error — something broke on their end |

When things go wrong, these codes tell you where to look. A 404 means the URL is wrong. A 500 means the server has a bug.

## Try It Yourself

Let's explore the web with Claude Code and your browser. First, open your browser's developer tools (right-click → Inspect → Network tab). Then visit any website and watch the requests appear.

Now ask Claude:

> "Explain what happens from the moment I press Enter after typing 'google.com' until I see the Google homepage. Be specific about each step."

Then try:

> "If I see a 404 error on a website, what are the possible causes? How would I investigate?"

Finally:

> "What's the difference between HTTP and HTTPS? Why does it matter?"

---

**Next:** [05 - What Databases Are](05-databases.md)
