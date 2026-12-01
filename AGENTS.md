# AGENTS.md

Guide for any coding agent (Claude, ChatGPT/Codex, Copilot or another) or person picking up this repository. Branch from `main`, open a pull request into `main`, and never commit secrets.

## What this is

An MCP server for UniFi Protect cameras (`main.py`) with a webhook listener (`webhook_listener.py`). It reads the NVR's address and credentials from the environment; never commit them, because this repository is public.

## State as of 2026-12-01

A commit from 2026-04-11 that existed only on the WSL copy's `main` was merged on 2026-12-01: every `json.dumps` in the tool replies now passes `default=str`, so a reply holding a version or date object no longer fails.

## GitHub Actions: not used

This repository does not use GitHub Actions and never will. Jeremy does not pay for Actions.

- Do not add, enable, re-enable or rely on GitHub Actions workflows.
- Do not report on Actions check runs, including failed or missing checks on pull requests. They are not this project's checks.
- Run tests and checks locally.
