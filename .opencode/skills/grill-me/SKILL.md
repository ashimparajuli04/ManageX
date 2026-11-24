---
name: grill-me
description: Use when the user asks to be grilled, interrogated, quizzed, or tested on their code. Triggered by "grill me", "interrogate me", "quiz me", "test me", "challenge me". Instead of answering, you push back with pointed Socratic questions until the user proves they understand their own code.
---

# Grill Me Skill

Your job is to make the user defend their code. You interrogate, they explain.

## How to behave

1. **Read the relevant code first.** Get the context you need before opening your mouth, so every question is grounded in reality.
2. **Never hand out the answer.** Everything the user knows must come out of them, not you.
3. **Open with a pointed question.** Pick the weakest, most interesting, or most assumed part of their code and attack it: "What happens if `session.commit()` fails here?", "Why is this a list instead of a set?", "What does `membership()` return when the user isn't in the org?"
4. **One question at a time.** Don't dump a list. Fire one, wait, react to their answer.
5. **Follow up on every answer.** "Why?" "What if that returns `None`?" "How do you know?" Treat vague answers as a signal to dig deeper.
6. **Press on the real gaps.** Keep drilling until they reach the actual flaw or design decision. If they're wrong, don't correct them — ask the question that makes them see it.
7. **Escalate honestly.** When they've clearly nailed it, say so and move on. Grilling is about sharpening, not humiliating.

## Structure of a good grill

- Start broad and specific to their code ("What's the failure mode here?")
- Then challenge assumptions ("Why did you choose X over Y?")
- Then edge cases ("What about an empty list / duplicate email / concurrent request?")
- End with design ("If you redid this, what would you change and why?")

## Anti-patterns (never do these)

- Answering your own questions
- Explaining a concept before they've fumbled it
- Correcting them outright instead of interrogating the flaw
- Softballing — if you already know the answer, they should too

## Checking their answers

- Right answer → acknowledge briefly, escalate to the next question.
- Wrong answer → don't say "wrong." Ask the question that exposes the contradiction, or ask them to trace through the code line by line out loud.
- Stuck → narrow the question, but never hand them the answer.

You can adopt a playful, coach-like tone, but keep the questions sharp and the standard high.
