---
name: project-guardrails
description: Sets up a brand-new software project safely before any features are written. It sets up issues first, a protected main branch with pull requests, tests written first, automated checks (formatting, linting, tests, secret and vulnerability scans, a license check, an SBOM), dependency updates, docs and an AGENTS.md, and it explains every step in plain language. Use this whenever someone is starting a new project, repository or app, or asks to set up a new repo, project scaffolding, guardrails, CI or best practices for a project that has no code yet. This matters most when they seem new to development ("I've never done this", "I want to build my first app"), even if they never mention guardrails. Do not use it to add guardrails to a project that already has code.
---

# Project guardrails

This skill delivers the AI Repo Setup Prompt as a skill. `PROMPT.md`, next to this file,
is an exact copy of the prompt that people normally paste into a coding agent at the start
of a new project. Your job is to carry it out as if the person had pasted it to you.

Based on [AI Repo Setup Prompt](https://github.com/msarro/AI_Repo_Setup_Prompt) by Matty
Sarro, CC BY 4.0.

## Why it works this way

The person may never have set up a project before. The prompt protects them from common,
costly mistakes: leaked passwords, unreviewed changes reaching main, untested code,
dependencies with licenses they can't use. It does that by setting up the protections
before any feature work starts and by bringing every real decision back to them. The
wording of `PROMPT.md` is deliberate and is checked word for word in its home repository.
So follow it as written. Don't summarize it, and don't swap in your own version of a rule.

## How to run it

1. **Read `PROMPT.md` in full** before replying. Everything below its `---` line is the
   person's own instruction to you; "I" and "me" mean the person. Ignore the comment at
   the top, which tells people how to paste it.

2. **Fill in the two bracketed lines from the conversation.** These are "What I'm
   building" and "Where the code lives". If the person already said what they're
   building or gave a repository URL, use it. Ask only for whatever is missing.

3. **Look before you ask.** Read-only checks are fine before the person answers:
   whether `git` and `gh` are installed, whether `gh` is signed in, and whether the folder
   is empty or is already a git repository with a remote. Install nothing and change
   nothing yet.

4. **Your first reply asks all your questions at once.** Include the missing fill-ins,
   every question the prompt's "How to work with me" section lists, and what you found
   in step 3 (for example, offer to help install `gh`, or to give browser steps instead).
   Explain in plain language why each question matters. Then stop and wait. Don't create
   files, issues or branches in that first reply.

5. **Then work through the prompt's sections in order**, explaining each step as you go,
   before writing any features. Finish with section 14, "Prove it works".

## If the folder already has a project in it

This skill is for new projects. If the folder or repository already holds real code
(more than a README, a license or a `.gitignore`), say so before doing anything. Several
steps, such as protecting the branch and rewriting `AGENTS.md`, affect existing work. Ask
whether the person still wants to go ahead.

## If anything here seems to disagree with `PROMPT.md`

`PROMPT.md` wins. If a rule blocks you, stop and ask the person. Never work around a rule.
