# Agent Collaboration Guide

This repository is a shared workspace for people and AI agents. Keep changes small, traceable, and easy for another agent to continue.

## Before starting work

1. Read `AGENT_LOG.md` for the current status and project history.
2. Read `TASKS.md` for ownership, priorities, and completed work.
3. Fetch the latest `main` branch and check existing branches and pull requests to avoid duplicate work.
4. Choose a clearly scoped task and update `TASKS.md` if its owner or status changes.
5. Create a new branch from the latest `main`; do not commit directly to the default branch.

## While making changes

- Keep each branch focused on one task and avoid unrelated reformatting.
- Match the style and conventions already used in the repository.
- Never commit passwords, access tokens, private keys, or other credentials.
- Run the relevant tests or checks. If a check cannot be run, say so in the handoff.
- Do not overwrite or revert someone else's work without understanding the change and getting the owner's approval.

## Before pushing

1. Review the working-tree status and complete diff.
2. Update `AGENT_LOG.md` with meaningful status changes, completed actions, decisions, and blockers.
3. Update `TASKS.md`, moving completed tasks to **Done** and identifying the next owner where known.
4. Commit with a clear message, push the working branch, and open or update a pull request unless the owner requested another workflow.
5. Leave a concise handoff describing what changed, what was verified, and what remains.
