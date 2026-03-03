# Concepts

Background mental models for the workflow plugin. Not executable instructions.

## LLM = Operating System

| OS Concept | AI Agent Equivalent | Implication |
|---|---|---|
| System config (`/etc/`) | CLAUDE.md | Persistent project knowledge — survives resets |
| RAM | Context window (~200K tokens) | Fills in 15-30 min of active coding |
| Swap (lossy) | Auto-compression | Old context summarized, details lost |
| Programs (`/usr/bin/`) | Skills | Reusable abstract task programs |
| Subprocesses | Sub-agents | Reduce context pressure, not just speed |
| Syscalls | Tool use (Bash, Git, Read…) | Interface to the outside world |
| User (hardware) | Human | Source of creative decisions and judgment |

## Three-Layer Automation

| Layer | Tool | What it automates | Example |
|---|---|---|---|
| Mechanical | Makefile / scripts | Repeatable commands | `make test`, `make lint` |
| Memory | CLAUDE.md | Persistent project knowledge | Conventions, architecture, commands |
| Behavioral | Skills | Abstract workflows (require reasoning) | `/workflow`, `/issue-to-pr` |

Makefile automates _mechanical_ tasks — same thing every time.
Skills automate _abstract_ tasks — require reasoning, adaptation, human decisions.
