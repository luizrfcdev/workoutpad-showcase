# WorkoutPad

A workout log where you write your training as a plain note and AI turns it into structured data, with no forms to fill in.

**Live demo:** not available yet, the app is in development. Screenshots are in [my portfolio](https://luizrfcdev.github.io/#workoutpad).

## Features

* Write or dictate a workout the way you would in a notes app
* Review and correct what the AI understood before saving
* Get a question about missing data instead of a guessed value
* Save workout plans and start a session from one
* See training days on a calendar, and load and volume progress on charts

## Tech stack

* Flutter + Dart for the app, with BLoC for state management
* PostgreSQL, authentication and Edge Functions (TypeScript) on Supabase
* DeepSeek as the main LLM, with Gemini as fallback
* Drift for the local cache
* Flutter and Deno tests

## Getting started

The source code is private and there is no public build yet. This is what happens to each note:

1. The app sends the note with examples of how you write, taken from workouts you confirmed.
2. The server asks the LLM for structured data and validates the response.
3. If the main model fails or takes too long, the server tries the second one.
4. The app asks about anything missing, and you confirm before it saves.

I'm happy to walk through the code in an interview.

## Technical decisions

* Why missing values stay empty: a blank becomes a quick question, while a wrong number could go unnoticed in your history.
* Why examples come from your own history: everyone abbreviates differently, and the model learns your notation.
* Why no embeddings: one person's history is small enough to find examples by matching exercise names.
* Why the server picks the model: switching providers is a configuration change, not an app release.
* Why the fallback runs only after a failure: calling both models at once would pay for two answers every time.
