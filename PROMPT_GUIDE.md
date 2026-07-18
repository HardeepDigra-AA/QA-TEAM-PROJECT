# Prompt Guide (Smart Keywords Registry)

Recognize and act on these keywords immediately:

- `/init` - Generate `AI_HANDOFF.md` and `PROMPT_GUIDE.md` if they don't exist, and setup the roadmap.
- `/plan [Feature]` - Execute Phase 1 (Planning).
- `/tdd` - Execute Phase 2 (Write failing tests).
- `/code` - Execute Phase 3 (Mentored coding).
- `/test` - Execute Phase 4 (Validation & Regression metrics).
- `/review` - Execute Phase 5 (Sonar checks & Independent AI Peer Review).
- `/learn` - Execute Phase 6 (Generate the Learning Block and Real-world examples).
- `/wrapup` - Log tokens used, update model traceability in handoff file, and commit to Git.

**FINAL RULE:** If a new session starts without `/init`, instruct the AI to read `AI_HANDOFF.md` to resume workflow, fully aware of token usage, model history, and code traceability.
