---
subject: "Lesson 5: the review answer most tools leave out"
status: draft
sent_date: ""
archive_url: ""
---

Most code review tools give you two answers: approve or request changes. The most useful one is missing: "I couldn't check enough to say." When agents write the code, pull requests get cheap, tidy and well described, which are exactly the qualities that make a reviewer relax.

Lesson 5 is about the merge decision. It comes down to three questions: does the change do the task and only the task, is there evidence for the exact commit, and has someone other than the author judged it? It covers why approvals belong to a commit, and the three verdicts the reviewer in my orchestrator returns: blocked, no blockers, and incomplete. Including the time that reviewer was so careful it called any pull request without CI "incomplete."

Read it here: https://rustyeddy.com/software/ai-code-review-checklist/

It ends with an AI code review checklist split into what a script checks and what a person decides.

One question: on your team, what does "approved" actually mean, and does it still mean that after the author pushes again? Hit reply. I read every answer.

Rusty

P.S. Lesson 6 is delivery: merged isn't delivered, and delivered isn't working.
