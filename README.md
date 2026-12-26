# WorkoutPad

A fitness log where you type your workout as free text and an LLM turns it into structured data that you review before saving. In development.

> Source code is private.

<!-- Screenshots (add the files to docs/ and remove these comment markers):
![Free-text input](docs/input.png)
![Parsed workout under review](docs/parsed.png)
-->

## How it works

1. You write the session the way you'd write it in a notes app.
2. The server sends it to the LLM with few-shot examples taken from your latest confirmed workouts, without embeddings.
3. The response is validated. If it fails, a fallback parser runs, so the app never shows a broken result.
4. You review and edit the parsed workout, then save.

## Design decisions

- **Provider fallback:** the server picks the LLM provider, DeepSeek first and Gemini when the main one is down.
- **Personal few-shot examples:** examples come from each user's own history, so they match how that user writes.
- **Human in the loop:** the model suggests, the user confirms.

## Stack

Flutter, Dart, DeepSeek and Gemini APIs
