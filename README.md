# AMIIC Prompt Improver

A free browser tool by AMIIC AI. Paste a rough prompt, pick a goal, tone and length, and get a clearer prompt back with a plain-English list of what changed. Anything the tool cannot know is marked as a [placeholder] for you to fill in.


[![Live demo](https://img.shields.io/badge/live-demo-brightgreen)](https://amiic-prompt-improver.pages.dev) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Screenshot](screenshot.png)

Live: https://amiic-prompt-improver.pages.dev

## Use it

Open the link above. No account or key needed.

- Instant mode uses the free Pollinations service (about one improvement every 45 seconds per person). Do not paste private or sensitive text.
- Groq key mode uses your own free Groq key. The key stays in your browser tab and is sent only to Groq.

## Run it yourself

`index.html` is a single self-contained file (built from a React app). Open it in a browser, or host it on any static host such as Cloudflare Pages or GitHub Pages.

## Tested on

English, Spanish and Arabic prompts, very short and very long input, vague input, HTML/script text, prompt-injection attempts, rude requests and prompts containing passwords. See the changelog below.

## Changelog

- Shows a clear message instead of a refusal when the free service filters a request.
- Treats a 503 from the free service like the wait-and-retry message.
- Auto text direction for right-to-left languages.
- Input limited to 6,000 characters.

## Licence

MIT. See LICENSE.
