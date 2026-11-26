# Open Chat

A single-file AI chatbot interface for OpenRouter. It includes a responsive dark layout, chat history for the current tab, model selection, and streaming-ready chat request handling.

> [!IMPORTANT]
> This is a static site. It is not “local AI,” and it does not provide unlimited access. OpenRouter is a cloud service, and model usage is subject to OpenRouter pricing and provider availability.

## Features

- One-file implementation: `index.html`
- OpenRouter model selector
- User-provided API key
- Responsive desktop and mobile layout
- In-tab conversation state
- No dependencies or build step
- No API key embedded in the source

## Security

Never paste a shared or private API key into the HTML.

The browser interface requires each visitor to enter their own key. The key is:

- Stored only in JavaScript memory
- Cleared by refreshing or closing the page
- Sent directly to OpenRouter
- Never saved to `localStorage`, cookies, or the repository

For a public website, a backend proxy is required if you want to protect a shared key. GitHub Pages is static hosting and cannot securely keep server-side secrets.

## OpenRouter Setup

1. Create or sign in to an OpenRouter account.
2. Generate an API key at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys).
3. Open `index.html`.
4. Click **OpenRouter API key** or send a message.
5. Enter the key beginning with `sk-or-v1-`.
6. Choose a model and begin chatting.

## Run Locally

No installation is required:

```bash
python3 -m http.server 4173
