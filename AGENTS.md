# VIDAA Home agent instructions

"Continue VIDAA Home" means resume development now. The owner should not have to repeat the brief.

1. Verify the project and branch, inspect git status and fetch the latest remote work if connected. Preserve uncommitted edits. Fast-forward only when safe. Read README.md, PROJECT.md, PROGRESS.md, TASKS.md, DESIGN.md and DECISIONS.md in this project. Reconcile the log with recent commits and open PRs.
2. Follow the owner's latest instructions. Pick the first ready item in TASKS.md. Work through unblocked steps, including implementation and testing, without stopping at a plan. Use a short plain-English question only for missing decisions or physical actions. Never claim a hardware test passed from a simulation.
3. Keep the UI and device adapter separate. Review upstream licensing, maintenance, permissions and compatibility before importing anything. Record the exact revision, license and attribution for reused code. Use only owner-authorized pairing and supported device controls. No firmware changes, root, security bypasses or deleting system apps. Preserve the stock home and document undo steps.
4. Work offline first. No TV changes before the owner approves the preview. Do not require LAN access to develop in Codex Web. Never upload credentials, pairing artifacts, device identifiers, private screenshots, network addresses or logs containing them. Check the staged diff for secrets and unrelated files.
5. Test the work. Update TASKS.md and PROGRESS.md in the same commit as the changes. Include evidence, failed or skipped checks, exact next action and any owner input. Update decisions if the design changes. Commit relevant code, docs, tests and safe assets. Push to the project's designated branch when available. Never force-push. If the environment requires a PR, publish the work branch and provide the PR link or explain exactly what remains local. Verify the remote revision before saying it is uploaded.
6. Finish with a short recap, test status, GitHub branch and commit, and the next action. GitHub is the shared record. No background communication between chats is assumed.

This project lives at the root of VIDAA-Home. Keep it separate from NATHEN and ONYX. The integration branch is main. On a Codex work branch, target main with a PR and report whether it merged.
