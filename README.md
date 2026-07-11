# 24/7 Website Chatbot — Setup Guide

Your site now has a floating chat widget (bottom-right) that answers visitor
questions about Mujahid's background, skills, projects, and how to get in
touch — automatically, any time of day.

## What was added
- **`index.html`** — chat button + chat panel UI, styled to match your
  existing site (colors, glass effect, dark mode support).
- **`api/chat.js`** — a serverless backend function that safely calls the
  Claude API. It contains the chatbot's "knowledge" (your bio, skills,
  projects, contact info) as a system prompt.

The browser never talks to the Claude API directly — it only talks to
`api/chat.js`, which holds your API key privately on the server. This is the
secure way to do it; putting an API key directly in `index.html` would let
anyone steal it from your page source.

## Setup (Vercel — easiest option, free tier available)
1. Get a Claude API key at https://console.anthropic.com (Settings → API Keys).
2. Push this project (`index.html`, `profile.jpg`, `api/chat.js`) to a GitHub repo.
3. Go to https://vercel.com → **New Project** → import that repo.
4. In the project's **Settings → Environment Variables**, add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key from step 1
5. Deploy. Vercel automatically detects `api/chat.js` as a serverless function
   at `/api/chat` — no extra config needed.

## Setup (Netlify — alternative)
1. Same as above for the API key, but add it under **Site settings →
   Environment variables**.
2. Move `api/chat.js` to `netlify/functions/chat.js` and use the Netlify
   export shown in the comment at the bottom of that file.
3. In `index.html`, change `CHAT_ENDPOINT` to `/.netlify/functions/chat`.

## Testing locally
You'll need a local server that supports serverless functions, e.g.:
```
npm install -g vercel
vercel dev
```
Then open the local URL it gives you — the chat widget will work end-to-end.

Opening `index.html` directly as a file (`file://...`) will **not** work for
the chatbot, since there's no backend to call — the rest of the site will
still look and work fine.

## Customizing the bot's knowledge
Edit the `SYSTEM_PROMPT` constant near the top of `api/chat.js`. Add new
projects, skills, or FAQs there — no need to touch the front-end code.

## Cost
Each visitor message costs a small fraction of a cent (Claude Sonnet
pricing). For a personal portfolio site, typical usage costs a few dollars
a month at most. You can monitor usage/spend in the Anthropic Console.
