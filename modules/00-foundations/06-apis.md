# What APIs Are

APIs are how different pieces of software talk to each other. Understanding APIs unlocks a huge amount of what's possible as an operator — integrating services, pulling data from external sources, and connecting systems together.

## API: Application Programming Interface

Think of an API as a menu at a restaurant. The menu tells you:
- What dishes are available (what you can ask for)
- What's in each dish (what you'll get back)
- How to order (the format of your request)

You don't need to know how the kitchen works. You just need to order from the menu correctly, and you'll get your food.

An API works the same way. It tells software:
- What operations are available
- What information to send
- What you'll get back

## A Real-World Example

Let's say you're building an app that shows the weather. You don't have weather satellites — you need to get weather data from someone who does.

Weather.com has an API. Their menu might include:
- **Get current weather** — send a city name, receive temperature and conditions
- **Get forecast** — send a city name, receive 7-day forecast
- **Get alerts** — send a location, receive any active weather alerts

Your app sends a request to Weather.com's API: "What's the current weather in Austin, TX?"

Weather.com's server processes this and responds with data:
```json
{
    "city": "Austin",
    "temperature": 75,
    "conditions": "Partly Cloudy",
    "humidity": 45
}
```

Your app takes this data and displays it nicely to users. The users never know (or care) that the data came from Weather.com's API.

## How API Requests Work

Most modern APIs use HTTP (the same protocol as websites). An API request looks like:

```
GET https://api.weather.com/current?city=Austin&apikey=abc123
```

Breaking this down:

| Part | What It Means |
|------|---------------|
| `GET` | The type of request (just reading data) |
| `https://api.weather.com` | The API server |
| `/current` | The specific operation (endpoint) |
| `?city=Austin` | Parameters (what you're asking about) |
| `&apikey=abc123` | Authentication (proving you're allowed) |

The response comes back as data, usually in JSON format (a structured text format that's easy for code to read).

## Request Types (HTTP Methods)

Different operations use different request types:

| Method | Purpose | Example |
|--------|---------|---------|
| `GET` | Read data | Get a user's profile |
| `POST` | Create new data | Create a new account |
| `PUT` | Update existing data | Update email address |
| `DELETE` | Remove data | Delete an account |

This maps to the CRUD operations from the database section: Create=POST, Read=GET, Update=PUT, Delete=DELETE.

## Authentication: Proving Who You Are

Most APIs require authentication — you need to prove you're allowed to use them. Common methods:

**API Keys**: A secret code you include with requests. Like a password for your application.

```
apikey=abc123def456
```

**Keep these secret!** Anyone with your API key can make requests as you.

**OAuth**: A more secure system where users authorize your app to access their data. Used when your app needs to access user's accounts (Google, Twitter, etc.).

**Tokens**: Temporary credentials that expire. You log in, get a token, use it for a while, then get a new one.

## API Documentation

Every API has documentation — the instruction manual telling you how to use it. Documentation typically includes:

- **Endpoints**: What URLs to call for different operations
- **Parameters**: What information to send
- **Responses**: What data you'll get back
- **Authentication**: How to prove you're allowed
- **Examples**: Sample requests and responses
- **Rate limits**: How often you can make requests

When Claude Code integrates with an API, it reads this documentation to know how to make correct requests.

## Common API Patterns

**REST APIs**: The most common type. Uses HTTP methods (GET, POST, etc.) and URLs that represent resources.

```
GET /users/123        → Get user 123
POST /users           → Create a new user
PUT /users/123        → Update user 123
DELETE /users/123     → Delete user 123
```

**Webhooks**: "Reverse" APIs where the server calls you when something happens. Instead of asking "any new orders?" every minute, you say "call me when there's a new order."

**Rate Limiting**: APIs limit how many requests you can make (e.g., 100 per minute). Make too many, and you get blocked temporarily.

## Why APIs Matter for Operators

As an operator, you'll often connect different services:
- Pull data from one system into another
- Send notifications when events happen
- Integrate third-party features (payments, maps, email)
- Automate workflows across tools

Understanding APIs helps you:
- Know what's possible (most services have APIs)
- Recognize what Claude is doing when it integrates services
- Debug when integrations fail
- Ask for the right things ("Can we use their API for that?")

## Try It Yourself

Let's explore APIs with Claude Code. Ask:

> "Explain how a mobile app that shows your bank balance uses APIs to get that information securely. Walk me through the request and response."

Then try:

> "If I wanted to build an app that sends me a text message when a specific stock price changes, what APIs might be involved? Don't write code, just explain what systems would need to talk to each other."

Finally:

> "What happens if an API is down or not responding? How would an application handle that gracefully?"

---

**Next:** [07 - Security Basics](07-security-basics.md)
