# WorkoutPad

Write your workout as a plain note, and AI turns it into an organized log with progress charts.

## The problem

Most workout apps make you fill in a form for every set and follow a fixed plan, even when the machine you need is taken. A notes app is much faster, but **it can't show whether you're getting stronger**.

## The solution

WorkoutPad is as quick as a note, and it does the organizing for you.

| 1. Write it your way | 2. Get an organized log | 3. Follow your progress |
| --- | --- | --- |
| <img src="images/note.png" width="250" alt="Workout written as a plain note, with sets, reps and weight"> | <img src="images/log.png" width="250" alt="List of past workouts grouped by month"> | <img src="images/progress.png" width="250" alt="Chart with the heaviest load per workout"> |

### How it understands your notes

1. **It learns your style:** the AI gets examples from workouts you already confirmed.
2. **It asks instead of guessing:** a missing weight becomes a quick question, not a made-up number.
3. **You have the last word:** nothing is saved until you review it.

## Under the hood

In a test with 5 of my real workouts, the AI read over 99% of the values correctly. If the main model fails or takes too long, the server tries a second one.

**Stack:** Flutter · BLoC · TypeScript · PostgreSQL · Serverless functions · Local database · LLM API

<sub>In development.</sub>
