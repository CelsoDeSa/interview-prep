# AI Prep Workflow

This file defines the setup workflow for creating a new interview-prep track.

Use it when:

- the repository has no flashcards yet
- the user wants to prepare for a new role/company/interview type
- the user asks to regenerate flashcards from research

Once flashcards exist and the user is practicing, stop referring to this workflow unless they ask to start over or add a new prep track.

## Step 1: Ask what the prep is for

Ask targeted questions before generating flashcards:

1. What role are you preparing for?
2. What company, client, or interview process is this for?
3. What seniority level?
4. When is the interview?
5. What is the expected format?
   - live coding
   - take-home review
   - system design
   - behavioral
   - domain knowledge
   - language/framework fundamentals
6. What technologies, domains, or competencies should be covered?
7. What does the user feel weakest on?
8. Are there resume claims that need special preparation?

## Step 2: Populate `ai-research/`

Ask the user to provide research as Markdown files or pasted content.

Good research sources include:

- job descriptions
- recruiter notes
- public interview reports
- company hiring-process pages
- role-specific study guides
- resume summaries
- technology notes
- mock interview transcripts
- AI-generated topic explanations

Save or ask the user to save these files under `ai-research/`.

Use descriptive filenames:

```text
ai-research/company-process.md
ai-research/job-description.md
ai-research/resume-gap-analysis.md
ai-research/topic-system-design.md
```

Do not save secrets or private sensitive documents intended to stay local in a public repository.

## Step 3: Read and extract interview topics

Read all Markdown files in `ai-research/`.

Extract:

- likely questions
- required concepts
- coding exercises
- behavioral stories
- company-specific expectations
- common failure points
- role-specific trade-offs
- seniority-specific expectations

Group topics by theme.

Example themes:

- `behavioral`
- `coding`
- `system-design`
- `architecture`
- `database`
- `language-fundamentals`
- `framework-fundamentals`
- `debugging`
- `security`
- `testing`
- `devops`
- `domain-knowledge`

## Step 4: Generate flashcards

Create one Markdown file per flashcard under `flashcards/<theme>/`.

Required format:

```md
Score: 0
Probability: high|medium|low
Type: theory|coding|debugging|system-design|behavioral

# Short Title

## Question

The question an interviewer might ask.

## Brief Answer

A concise answer the candidate could give first.

## Comprehensive Explanation

A fuller explanation with examples, trade-offs, risks, code, edge cases, or follow-up points.

## Practice Prompt

Optional coding task, follow-up, or rehearsal prompt.
```

Guidelines:

- `Probability: high` for likely/common/core questions.
- `Probability: medium` for plausible but less central questions.
- `Probability: low` for edge cases, deeper internals, or less likely questions.
- `Type: coding` should include expected implementation ideas and complexity when relevant.
- Behavioral cards should encourage STAR answers.
- Comprehensive explanations should be complete even when research notes are shallow.

## Step 5: Create `context/covered.md`

After generating flashcards, create or refresh `context/covered.md`.

Suggested format:

```md
# Coverage Tracker

## Summary

- Total cards: 0
- Covered: 0
- Remaining: 0

## Cards

### theme-name

- [ ] Score: 0 | Probability: high | Type: theory | `flashcards/theme-name/example.md` | Example Title
```

The mock interviewer should update this file after each answered card.

## Step 6: Switch to practice mode

Once flashcards exist, the main workflow is mock interviewing from `AGENTS.md`:

- ask one question
- wait for the user's answer
- score the answer
- update the flashcard
- update `covered.md`
- explain missing pieces
- repeat weak cards over time

Do not keep asking setup questions unless the user wants a new prep track or new research has been added.
