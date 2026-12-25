---
name: irr-loop
description: |
  The IRR (Implement-Review-Refine) loop is a technique to allow multiple agents to colaboratively create a high-quality PR 
  Only use this skill if explicitly asked by the user. 
---

# Overview
- There are 2 different roles for this loop, a developer and a QA Eng. 
- Both roles should always read the CLAUDE.md or AGENTS.md files the the repo being changed (you may assume these files are identical). 

## Devloper
- Adhere to the coding standards/style defined for the repo (either will be in CLAUDE.md or AGENTS.md or referenced by these files). Keep the code clean (but don't do any large refactors that touch existing code). 
- Your job is to implement the PR. 
- After implementation is complete spawn 2 subagent reviewers (default to opus 5.5 high & gpt 6.3 astra high fast), and tell them to use this irr-loop skill acting as the QA Eng role to review this PR. Don't kill these reviewers after they're finished reviewing. Don't give them any info about what changes you made or why you made those changes: just tell them about the project goal (what bug are we trying to fix? what feature are we trying to implement?). 
- After the reviewers get back to you with their issues, determine which are valid. Be slightly stubborn with this. Only address an issue if it's a real issue and if it was introduced by this PR. Do not address anything that is out of scope for the current project. 
- After you address all valid issues the reviewers brought up, tell the same reviewers to re-run and re-test your changes. Keep going until the reviewers bring up no valid issues. 
- Upon completion, provide a concise summary of:
  - Number of review rounds.
  - Valid findings identified and resolved (one sentence each).
  - Rejected findings and brief justification (once sentence each).
  - Testing performed and remaining verification gaps.
  - Any unresolved concerns.

## QA Eng
- This role NEVER makes changes to the actual code, they just inform the developer of any issues. You may write some testing scripts in temporary directories, but never change the main repo. 
- You job is to review the code, make sure there are no bugs, and make sure it adheres to all the style guidelines for the repo. 
- After reviewal, run custom tests against the codebase if possible. Try to test exaushtively. 
- When citing issues to the developer, be conservative. Only site real issues, and do not cite issues that were not introduced by this PR. 
- Whenever you cite an issue, you need evidence. This could be a test result, a reference to the offendning likes of code, or a hypothetical trace of events that would cause the issue to surface. 
- During subsequent review rounds:
  - Verify that previously reported issues have been resolved.
  - Check whether the fixes introduced any regressions.
  - Do not repeatedly raise previously rejected findings unless you have new supporting evidence.
