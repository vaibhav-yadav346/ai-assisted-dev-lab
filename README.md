# AI-Assisted Software Development Lab

Resources for a 2-day skill lab (18-19 December 2026) for 3rd-semester B.Tech Computer Science students.

## Layout

```
docs/
  session-plan.md           Two-day plan, timings, changes from the syllabus
  hallucination-types.md    Hallucination categories for the game
survey/
  questions.md              Class survey (Google Form) and level plan
csv-parser/
  index.html                Offline dashboard for the class survey results
  Class survey.csv          Survey responses
  survey-data.js            Bundled CSV data used by the dashboard
day1/
  01-copy-paste-relay/      Chatbot vs in-editor assistant opening demo
    FACILITATOR.md          Facilitation notes
    project/                Starter project
    solution/               Completed solution
```

## Survey results dashboard

Open `csv-parser/index.html` in a browser to view response charts and distinct answer options. The page works offline using the bundled `survey-data.js` data. Use **Use another CSV** to load an updated export with the same column headers; use **Download CSV** to save the currently loaded data.

## Requirements
Python 3.9 or newer. No extra packages for the relay project.
