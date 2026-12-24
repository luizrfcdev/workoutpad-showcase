# WorkoutPad

A fitness log where you write your workout as free text and AI turns it into structured data. In development.

> Source code is private.

**Stack:** Flutter, DeepSeek with Gemini as fallback

## Design decisions

- The LLM provider is chosen on the server, with a fallback if the main one is down.
- Few-shot examples come from the user's latest confirmed workouts, without embeddings.
- The user reviews and edits the parsed result before saving.
