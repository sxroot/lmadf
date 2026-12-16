# Year-Long Context Memory v1.0.0

A standalone Agent Skill for durable project context, designed for AI assistants and coding agents with authorized repository access. Compatible with LMADF but does not require it.

## Install
Copy this directory into the host's supported Agent Skills directory. Follow host-specific installation instructions. Chat-based assistants without skill loading can use SKILL.md as explicit project instructions.

## Activate
"Use year-long-context-memory for this project. Resolve the canonical repository, establish or reuse the authorized context index, and maintain material project context during active sessions."

## Files
- SKILL.md — core protocol.
- references/templates.md — compact context and recovery examples.
- references/evaluation.md — manual behavior checks.

Git-backed persistence requires repository access and authorized writes. This skill provides instructions, not a background service or a guarantee of automatic recall. Real project notes belong in their authorized repositories.
