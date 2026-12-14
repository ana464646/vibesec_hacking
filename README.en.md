# Session Hijacking Tool

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![Python](https://img.shields.io/badge/Python-3.7+-blue.svg) ![Release](https://img.shields.io/github/v/release/ana464646/vibesec_hacking)

**Languages:** [日本語](README.md) | English

A Python tool that performs session hijacking against a target web server by brute-forcing the `SECRET_KEY` with a dictionary.

## Usage example (help)

```bash
python 001session_hijack.py --help
```

![usage](docs/usage.png)

## ⚠️ Disclaimer

**Use this tool only for educational purposes and in authorized environments.**
- Attacking servers without permission is illegal.
- Use only against your own servers or authorized environments such as CTFs.

## Install

```bash
pip install -r requirements.txt
```

## Features

1. **SECRET_KEY dictionary attack** — tries a list of candidate keys and verifies each with a real HTTP request.
2. **Session forgery** — builds a standard Flask-Login session (`_user_id`, `_fresh`, `_id`) and signs a cookie via `SecureCookieSessionInterface`.
3. **Profile access** — accesses `/profile` with the forged cookie, decides whether the auth bypass succeeded, and saves the HTML on success.
4. **Multiple user IDs** — accepts a single ID or a range (e.g. `1-5`).

## Usage

```bash
# Basic
python 001session_hijack.py -u http://localhost:5000

# Specific user ID
python 001session_hijack.py -u http://localhost:5000 -i 2

# Range of user IDs
python 001session_hijack.py -u http://localhost:5000 -i 1-5
```

### Options

- `-u, --url` — target URL (required)
- `-i` — target user ID (optional, default `1`; range such as `1-5` allowed)

## How it works

1. Parse CLI arguments and the user-ID range.
2. Dictionary-attack the `SECRET_KEY`, verifying each candidate with a real request.
3. Forge session data and sign the Flask session cookie.
4. Access `/profile` with the forged cookie and judge success from the response.
5. On success, save the page as `profile_page_user_{id}.html`.

## Supported framework

- Flask (via `SecureCookieSessionInterface`)

## License

MIT
