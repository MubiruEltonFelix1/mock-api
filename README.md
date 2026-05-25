<div align="center">

<img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" />
<img src="https://img.shields.io/badge/PRs-Welcome-6366f1?style=for-the-badge" />
<img src="https://img.shields.io/badge/Status-Active-f59e0b?style=for-the-badge" />

<br /><br />

# mock-api

### Stop waiting for the backend. Ship anyway.

**mock-api** is a zero-database, config-driven local API server that spins up fully functional HTTP endpoints in seconds — powered by a single JSON file and realistic Faker-generated data.

[Getting Started](#-getting-started) · [How It Works](#-how-it-works) · [Configuration](#-configuration-reference) · [Real World Use](#-why-this-exists) · [Contributing](#-contributing)

</div>

---

## The Problem It Solves

Picture this: it is 9am on a Monday. You are a frontend engineer. The backend team is two sprints behind. Your task is to build a user dashboard that fetches from five different API endpoints — none of which exist yet.

You have three options:

| Option | Reality |
|--------|---------|
| Wait for the backend | Your sprint ends. Nothing ships. |
| Hardcode dummy data into your components | Your code is full of `if (DEV_MODE)` hacks you will forget to remove |
| Use **mock-api** | You define real endpoints in 3 minutes, build against them all day, and rip out zero lines when the real API arrives |

This tool eliminates the most common blocker in frontend development — **dependency on a backend that does not exist yet.**

---

## Why This Exists

Every serious engineering team in the world runs some version of this workflow. Companies like Stripe, Twilio, and GitHub publish sandbox environments because they understand the same truth: **developers cannot work on nothing.** They need something that responds, something that fails, something that behaves like the real world.

`mock-api` gives you that — locally, instantly, and with zero cloud cost.

This is also not a toy concept. Projects like [json-server](https://github.com/typicode/json-server) have **70,000+ GitHub stars**. WireMock, Mockoon, and Microcks are funded products solving this exact problem at enterprise scale. You are building the Python-native version of something the industry genuinely needs.

---

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/yourname/mock-api.git
cd mock-api
pip install -r requirements.txt

# 2. Define your endpoints
nano routes.json

# 3. Start the server
python cli.py start

# 4. Hit your endpoints
curl http://localhost:5000/users
```

Your terminal will light up with live request logs the moment traffic hits.

---

## How It Works

You define endpoints in `routes.json`. mock-api reads the file at startup, dynamically registers Flask routes, and returns Faker-generated data that matches whatever shape you described. No database. No ORM. No migrations.

```
┌─────────────────┐     HTTP request      ┌──────────────────────┐
│  Your frontend  │ ───────────────────▶  │  mock-api (Flask)    │
│  (React, Vue,   │                       │                      │
│   mobile app)   │ ◀───────────────────  │  reads routes.json   │
└─────────────────┘     JSON response     │  runs Faker on data  │
                                          │  applies delay_ms    │
                                          │  logs to terminal    │
                                          └──────────────────────┘
```

### Dynamic route registration

The key insight that makes this project non-trivial is that routes are **not hardcoded**. At startup, the server reads your config and calls `app.add_url_rule()` in a loop. Add a new route to `routes.json`, restart the server, and it exists — no Python file touched.

### Placeholder resolution

Response bodies use `{{placeholder}}` syntax. The generator walks your entire response structure recursively — through nested objects, arrays, anything — and replaces every placeholder with a value from Faker before the response is sent.

---

## Configuration Reference

`routes.json` is the only file you ever need to edit as a user.

```json
[
  {
    "method": "GET",
    "path": "/users",
    "status": 200,
    "delay_ms": 150,
    "response": {
      "users": [
        {
          "id":         "{{uuid}}",
          "name":       "{{name}}",
          "email":      "{{email}}",
          "phone":      "{{phone}}",
          "joined":     "{{date}}",
          "bio":        "{{sentence}}"
        }
      ],
      "total": 1,
      "page":  1
    }
  },
  {
    "method": "POST",
    "path": "/login",
    "status": 200,
    "delay_ms": 300,
    "response": {
      "token":      "{{uuid}}",
      "expires_in": 3600,
      "user": {
        "id":    "{{uuid}}",
        "name":  "{{name}}",
        "email": "{{email}}"
      }
    }
  },
  {
    "method": "GET",
    "path": "/products",
    "status": 200,
    "delay_ms": 80,
    "response": {
      "products": [
        { "id": "{{uuid}}", "name": "{{word}}", "price": "{{number}}" },
        { "id": "{{uuid}}", "name": "{{word}}", "price": "{{number}}" },
        { "id": "{{uuid}}", "name": "{{word}}", "price": "{{number}}" }
      ]
    }
  }
]
```

### Supported placeholders

| Placeholder | Example output |
|-------------|----------------|
| `{{uuid}}` | `a3f4c2d1-8b6e-4f0a-92c3-1e7d5b9a0f23` |
| `{{name}}` | `Sandra Okonkwo` |
| `{{email}}` | `s.okonkwo@example.com` |
| `{{phone}}` | `+256 701 234 567` |
| `{{address}}` | `14 Kampala Road, Nakasero` |
| `{{date}}` | `2024-03-17` |
| `{{uuid}}` | `7f3a1c9e-...` |
| `{{number}}` | `847` |
| `{{word}}` | `titanium` |
| `{{sentence}}` | `The pipeline runs every six hours.` |

### CLI options

```bash
python cli.py start                          # default: port 5000, routes.json
python cli.py start --port 8080              # custom port
python cli.py start --config my-routes.json  # custom config file
python cli.py start --port 3001 --config api/routes.json
```

---

## Real World Scenarios

### Scenario 1 — Frontend team blocked by backend

A mobile team needs to integrate a payment service. The payments backend is three weeks from being ready. With `mock-api`, they define `POST /payments/initiate` and `GET /payments/status/:id` in an afternoon, build the entire integration, and write tests — all before a single line of real backend code exists.

### Scenario 2 — UI testing in CI/CD

Automated browser tests (Playwright, Cypress) need consistent, predictable data. Real APIs are slow, flaky, and stateful. mock-api gives the test suite a fast, deterministic server that returns exactly the shape you configure — every run, zero variance.

### Scenario 3 — API design workshops

A team is designing a new API surface before any implementation begins. They run mock-api to prototype the contract, share a `routes.json` file with stakeholders, and iterate on the response shape from real frontend feedback — before a single sprint is committed.

### Scenario 4 — Teaching and onboarding

A new hire joins a team whose backend is not yet deployed to their local machine. They clone the frontend repo, run `mock-api`, and are fully productive in minutes — without Docker, database setup, or environment variables.

---

## Project Structure

```
mock-api/
├── README.md
├── requirements.txt
├── routes.json                  ← your endpoint definitions live here
│
├── mock_api/
│   ├── __init__.py
│   ├── server.py                ← Flask app + dynamic route dispatcher
│   ├── loader.py                ← JSON config reader + validator
│   ├── generator.py             ← recursive Faker placeholder resolver
│   ├── delay.py                 ← latency simulation
│   └── logger.py                ← rich terminal request logs
│
├── cli.py                       ← entry point
│
└── tests/
    ├── test_loader.py
    ├── test_generator.py
    └── test_server.py
```

---

## Tech Stack

| Tool | Role | Why it matters |
|------|------|----------------|
| **Flask** | HTTP server | The most widely used Python web framework — knowing it is table stakes for backend work |
| **Faker** | Realistic data generation | Used in test suites across thousands of production codebases |
| **rich** | Terminal output | Professional-grade CLI logging — the kind you see in real developer tools |
| **pytest** | Testing | The industry standard for Python testing |
| **argparse** | CLI interface | Stdlib — no extra dependencies, teaches you how real CLI tools are built |

---

## Contributing

Contributions are welcome, encouraged, and genuinely appreciated. This project exists to be improved.

### Before you start

1. Check the [Issues](https://github.com/yourname/mock-api/issues) tab — pick something labeled `good first issue` or open a new one describing what you want to build
2. Comment on the issue so others know you're working on it
3. Fork the repo and create a branch: `git checkout -b feature/your-feature-name`

### Development setup

```bash
git clone https://github.com/YOUR_USERNAME/mock-api.git
cd mock-api
pip install -r requirements.txt
pip install pytest pytest-cov
```

### Running tests

```bash
pytest tests/                      # run all tests
pytest tests/ -v                   # verbose output
pytest tests/ --cov=mock_api       # with coverage report
```

All tests must pass before a PR is reviewed.

### Contribution areas

**Good for first-time contributors:**
- Add new `{{placeholder}}` types to `generator.py` (e.g. `{{company}}`, `{{color}}`, `{{url}}`)
- Improve error messages in `loader.py` when `routes.json` is malformed
- Write tests for edge cases (empty response body, missing fields, invalid JSON)
- Add examples to the `routes.json` examples folder

**Intermediate:**
- Support path variables: `GET /users/<id>` returning a single user
- Add `error_rate` field to routes (e.g. randomly return 500 at 20% frequency)
- Request body validation for POST/PUT routes
- A `--watch` flag that hot-reloads when `routes.json` changes

**Advanced:**
- A web dashboard at `/_dashboard` listing all registered routes
- Response templating based on query parameters
- HTTPS support via self-signed certs

### Pull request checklist

- [ ] Tests written for new functionality
- [ ] All existing tests pass (`pytest tests/`)
- [ ] Code follows the existing style (no external formatter required — just be consistent)
- [ ] `routes.json` updated if you added new placeholder types
- [ ] PR description explains *what* you changed and *why*

### Commit message format

```
feat: add {{color}} placeholder to generator
fix: handle missing delay_ms field gracefully
test: add coverage for malformed routes.json
docs: add scenario for CI/CD testing use case
```

Types: `feat`, `fix`, `test`, `docs`, `refactor`, `chore`

---

## Roadmap

- [x] Dynamic route registration from JSON config
- [x] Faker-powered placeholder resolution
- [x] Simulated network delay per route
- [x] Rich terminal request logging
- [ ] Path variable support (`/users/<id>`)
- [ ] Error rate simulation
- [ ] Hot reload on config change
- [ ] Web dashboard UI
- [ ] HTTPS support
- [ ] Docker image

---

## License

MIT — do whatever you want with it. If this saves you time, consider starring the repo or opening a PR.

---

<div align="center">

Built by a first-year software engineering student who was tired of waiting for the backend.

**If this made your day easier, give it a star.**

</div>
