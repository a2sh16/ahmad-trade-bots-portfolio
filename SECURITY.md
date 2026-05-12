# Security & Sensitive Data Notice

## ⚠️ DO NOT PUBLISH — Sensitive Items

The following items exist in the private codebase and must **never** be committed to any public repository:

| Item | Location | Risk if Exposed |
|------|----------|-----------------|
| Alpaca API Key | `config/settings.py` | Full account access — unauthorized trades could be placed |
| Alpaca Secret Key | `config/settings.py` | Same as above |
| Telegram Bot Token | `shared/notifier.py` | Full bot control — messages could be sent or intercepted |
| Telegram Chat ID | `shared/notifier.py` | Combined with token = full bot access |
| OpenAI API Key | Environment variable | Billing exposure — unauthorized API usage |

## Safe to Publish (This Repository)

Everything in this showcase repository is safe for public viewing:
- Architecture diagrams (no internal logic)
- Product brief (no implementation details)
- Tech stack reasoning (no code)
- Metrics placeholders (no real account data)
- Demo guide (no credentials)

## Before Pushing to GitHub

Run this check:
```bash
grep -rn "API_KEY\|SECRET\|TOKEN\|PASSWORD\|CHAT_ID" . --include="*.py" --include="*.env" --include="*.txt"
```
If any results appear, do not push.

## Responsible Disclosure

If you discover a security vulnerability in this system, please contact the author directly rather than posting publicly.

---

*Security notice: May 2026 — Built by Ahmad*
