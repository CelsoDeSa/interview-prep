<img width="2560" height="1080" alt="image" src="https://github.com/user-attachments/assets/e54af98a-9e83-4bfe-8fb1-0294e73418f9" />

Listen to [Free Focus Music](https://celso.is/adhd) in my personal site.

# Interview Prep

A lightweight, AI-assisted interview preparation workspace that turns research notes into scored flashcards and runs realistic mock interviews.

The project was created after building a focused Rails interview-prep deck and realizing the structure is reusable for any interview: software engineering, data, product, design, leadership, sales, or company-specific preparation.

## Why this exists

Most interview prep gets stuck as long notes that are easy to read but hard to practice.

This project changes the workflow:

1. Collect research in Markdown.
2. Generate targeted flashcards from that research.
3. Practice one question at a time.
4. Score answers from `0` to `5`.
5. Revisit weak cards until the answers become interview-ready.

It is designed for candidates who want active recall, realistic pressure, and a persistent record of what still needs practice.

## How it works

The folder has three main areas:

```text
interview-prep/
├── AGENTS.md
├── README.md
├── ai-research/
├── context/
│   ├── ai-prep.md
│   └── covered.md
└── flashcards/
```

### `ai-research/`

Put research notes here as Markdown files.

Examples:

- company interview process notes
- role requirements
- resume-to-role gap analysis
- AI-generated study guides
- transcripts or summaries of mock interviews
- official docs or topic explanations

The research can be rough. The point is to collect enough context for the agent to generate useful flashcards.

### `context/ai-prep.md`

This is the first-run workflow.

It tells the agent how to ask what kind of interview prep is needed, how to collect research, and how to generate flashcards.

After the flashcards are created, normal use should focus on practicing from `flashcards/` rather than repeatedly rereading `ai-prep.md`.

### `context/covered.md`

This tracks which flashcards have been practiced and their current scores.

`Score: 0` means not covered yet. Any score above `0` means the card has been practiced at least once.

### `flashcards/`

Flashcards are grouped by theme folders.

Example:

```text
flashcards/
├── behavioral/
│   └── tell-me-about-yourself.md
├── system-design/
│   └── design-a-notification-system.md
└── coding/
    └── find-duplicates.md
```

Each flashcard should include:

```md
Score: 0
Probability: high
Type: theory

# Short Title

## Question

The question to ask.

## Brief Answer

A concise interview answer.

## Comprehensive Explanation

A deeper explanation with examples, trade-offs, code, or structure.

## Practice Prompt

Optional follow-up or coding exercise.
```

## Score system

The interviewer agent scores each answer from `0` to `5`:

- `0` = wrong / no usable answer
- `1` = very weak / mostly incorrect
- `2` = partial but missing key concepts
- `3` = acceptable but shallow
- `4` = good with minor gaps
- `5` = perfect / interview-ready

If an answer is below `5`, the agent should explain what was missing and give the complete interview-ready answer.

## How to use

### 1. Start a new prep track

Tell the agent something like:

> I want to prepare for a mid-level backend interview at Company X.

The agent should follow `context/ai-prep.md` first.

It will ask clarifying questions such as:

- What role are you preparing for?
- What company or interview process is this for?
- What seniority level?
- How much time do you have?
- Will there be coding, system design, behavioral questions, or domain questions?
- What technologies or topics should be covered?

### 2. Add research

Add Markdown files to `ai-research/`.

You can paste AI research, job descriptions, notes from recruiters, role requirements, or your own weak spots.

### 3. Generate flashcards

Ask:

> Generate flashcards from the research.

The agent should read `ai-research/`, identify likely interview topics, create theme folders under `flashcards/`, and write one Markdown file per question.

### 4. Practice

Ask:

> Run mock interview mode.

The agent should:

- read flashcards recursively
- prioritize `Probability: high`
- prefer lower scores first
- ask one question at a time
- wait for your answer
- score it
- update the flashcard score
- update `context/covered.md`
- provide corrections and comprehensive explanation when needed

## How to customize

### For a different role

Change the research files and regenerate flashcards.

Examples:

- frontend interview
- Rails interview
- Python data engineering interview
- product manager interview
- engineering manager interview
- DevOps/SRE interview
- sales engineering interview

### For a specific company

Add company-specific research:

- hiring process
- public candidate reports
- recruiter notes
- role description
- tech stack
- interview agenda

Then generate company-specific cards.

### For a different scoring strategy

Edit `AGENTS.md` and adjust:

- score definitions
- probability order
- whether to favor weak cards or new cards
- whether to ask follow-ups
- how strict scoring should be

### For coding-heavy interviews

Add more `Type: coding` cards and include:

- problem statement
- expected solution
- complexity analysis
- edge cases
- follow-up variations

### For behavioral interviews

Add cards that force STAR answers:

- Situation
- Task
- Action
- Result

Use the comprehensive explanation to include a strong answer structure, not a fake answer.

## Suggested workflow

1. Create research notes.
2. Generate 30–100 flashcards.
3. Practice high-probability cards first.
4. Repeat any card scored below `4`.
5. Stop adding new material close to the interview; practice recall instead.

## Public project note

This repository is intentionally generic. Do not commit private resumes, recruiter emails, proprietary company documents, secrets, or personal data. Keep sensitive prep notes local or ignored.
