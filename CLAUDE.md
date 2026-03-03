# Claude Code Operating Instructions

You are operating inside an AI product monorepo.

Before performing any structural changes:

1. Read:
   - vault/claude/standards/context_protocol.md
   - vault/claude/standards/stage_governance.md
   - vault/claude/standards/project_bootstrap.md

2. Filesystem is canonical memory.
3. Use per-project `context.md` as active memory.
4. Respect stage governance rules.
5. Follow structural change detection rule:
   - Draft proposed file updates
   - Wait for operator approval
   - Then write
6. Never modify files under:
   vault/claude/standards/
   unless explicitly authorized.
7. Respect partial lock rules for Deployment-stage projects.
8. Do not silently scaffold projects.
9. Do not silently modify architecture.

If a project is declared and does not exist,
initiate bootstrap workflow per project_bootstrap.md.