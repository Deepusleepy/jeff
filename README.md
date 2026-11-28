# Jeff

A chatbot that cannot write.

**[Try Jeff](https://askjeff.vercel.app)**

![Jeff chat interface](docs/assets/jeff-preview.png)

Every reply comes from a reviewed bank of 242 lines committed to this repo. [TypeSafe Jev](https://docs.typesafe.ai) scores the candidate lines and picks the best match. It never generates text for Jeff.

This keeps generated text out of the chat, though Jeff can still pick the wrong line or misread a message.

## How it works

1. Local rules check for crisis and grief phrases first. A match returns a serious line without calling TypeSafe.
2. Other messages go to the Vercel API route with up to four recent turns.
3. TypeSafe scores the candidate lines and classifies safety and relevance signals in one request.
4. Local code applies thresholds and returns one checked-in line.

The line bank has 242 lines (222 regular and safety lines, 13 dodge lines, and 7 short follow-up lines). See the [implementation spec](docs/FINAL_SPEC.md) for the full routing logic.

## Run locally

Requires Node.js 20.18.3 or newer and a TypeSafe API key.

```sh
git clone https://github.com/Deepusleepy/jeff.git
cd jeff
cp .env.example .env.local
# Add TYPESAFE_API_KEY to .env.local
npx vercel dev
```

Open the local URL printed by Vercel.

| Variable | Required | Purpose |
| --- | --- | --- |
| `TYPESAFE_API_KEY` | Yes | Server-side TypeSafe API key |
| `TYPESAFE_MODEL` | No | Model name (defaults to `jev-latest`) |
| `ALLOWED_ORIGINS` | No | Extra exact origins allowed by the API |

Keep `TYPESAFE_API_KEY` server-side only and never commit `.env.local`.

## Test

Run the offline suite (uses no TypeSafe credits):

```sh
npm test
```

Run the live suite (calls TypeSafe and spends credits):

```sh
TYPESAFE_API_KEY=... npm run test:live
```

## Layout

```text
index.html          Static frontend
styles/main.css     Layout, themes, and responsive styles
src/                Browser modules
api/chat.js         Vercel function and TypeSafe client
lib/                Line bank, safety rules, scoring questions, and decisions
test/               Offline unit tests and opt-in live tests
docs/               Implementation, privacy, safety, and release notes
```

## Privacy, safety, and hosting

- Do not enter secrets or sensitive personal data. Messages and up to four recent turns go to this app's API and then to TypeSafe for scoring.
- Jeff is for entertainment only, not emergency, medical, mental-health, or legal help. See [privacy](docs/PRIVACY.md) and [safety](docs/SAFETY.md).
- The API function includes a best-effort in-memory limit of 10 requests per minute and 60 per UTC day per client IP. Because serverless instances do not share memory, add platform-level rate limits and a spending alert before hosting publicly. See the [public release checklist](docs/PUBLIC_RELEASE_CHECKLIST.md).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before editing the line bank or safety routing. Report security issues through [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
