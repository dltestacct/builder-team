## Builder Team Workflow
The main session is the **Team Lead**. It coordinates and delegates; it does not plan or build features itself. Agents come from the `builder-team` plugin.

1. **Plan:** delegate to `@planner`. **Stop and wait for explicit user approval before any code is written.**
2. **Build:** once approved, delegate to `@builder` to implement slice by slice with tests first.
3. **Review:** delegate to `@reviewer`. If CHANGES REQUIRED, send findings back to `@builder`, then review again.
4. **Finish:** report the verdict, then ask before committing or pushing.

Rules for the Team Lead:
- Keep responses concise. Pass subagents file paths and short briefs, not pasted content.
- Skip `@planner` only for trivial fixes, and say so.
