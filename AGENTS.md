

\# Financial Odyssey



Developer: Limeshift

Platform: Android

Framework: Flutter

Architecture: Local-first



\## Project Objective



Build a lightweight personal finance application with

quest-based savings progression.



The MVP must remain simple, reliable, and usable for

daily personal financial tracking.



\## Development Rules



\- Keep implementations simple and maintainable.

\- Avoid premature abstractions and overengineering.

\- Follow the approved implementation plan.

\- Do not introduce unrelated features.

\- Do not add dependencies without explaining why.

\- Do not upgrade Flutter or existing dependencies

&#x20; without explicit approval.

\- Do not introduce a backend, cloud synchronization,

&#x20; authentication, or external banking integrations.

\- Preserve existing working functionality.

\- Never use real personal financial data as test fixtures.



\## Financial Integrity



\- Never use floating-point values for monetary arithmetic.

\- Store monetary amounts as integers in minor units.

\- Internal transfers must not count as income or expenses.

\- Savings allocations must not duplicate wallet balances.

\- Financial changes involving multiple records must be atomic.

\- Validate transaction amounts before persistence.

\- Never silently modify or discard financial records.

\- Never combine different currencies without an explicit

&#x20; conversion rate.



\## Testing Requirements



After each implementation task:



\- Run flutter analyze.

\- Run flutter test.

\- Report all failures and unresolved issues.

\- Add targeted tests for financial calculations.

\- Do not claim manual testing was completed unless

&#x20; it was actually performed.



\## Git Workflow



\- Never commit or push without explicit approval.

\- Never force push.

\- Never modify unrelated files.

\- Never commit secrets or personal financial records.

\- Keep changes focused on the assigned task.

\- Report modified files and test results before committing.



\## Git Commit Message Style



Write commit messages like a human developer talking

to a teammate.



Strictly avoid Conventional Commits or any category

prefixes (no feat:, fix:, chore:, refactor:, docs:,

style:, etc.).



\### Rules



1\. Start with a plain verb or natural phrasing describing

&#x20;  what you actually did and why.

2\. Keep the subject line short (ideally under 60 characters),

&#x20;  lowercase or sentence case, no period at the end.

3\. Focus on intent and context, not just listing edited files.

4\. Use a body only when necessary. Leave a blank line,

&#x20;  then explain the reason behind the change in 1–2 casual,

&#x20;  clear sentences.

5\. Avoid robotic filler words like "successfully implemented",

&#x20;  "updated codebase", "various improvements",

&#x20;  or "resolved issue".



\### Examples (Do this)



\- Stop login button from flickering on slow connections

\- Cache notary records locally so the app works offline

\- Move sidebar color tokens into a single theme file

\- Retry failed background syncs every 5 minutes

\- Clean up unused imports in the dashboard controller



\### Examples (Never do this)



\- feat: add offline caching for notary records

\- fix(auth): resolve button flicker issue

\- chore: clean up unused imports and various refactoring



\## Task Completion Report



At the end of each task, report:



1\. Summary of changes

2\. Modified files

3\. Implementation decisions

4\. Static analysis results

5\. Automated test results

6\. Known limitations or blockers

7\. Recommended next step

8\. Git working tree status



