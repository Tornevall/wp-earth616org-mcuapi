# Repository instructions

- Keep code and comments in English. Preserve the WordPress widget and existing public integration contracts.
- Sanitize input, escape output and keep credentials server-side.
- Preserve Composer compatibility requirements unless a deliberate change is approved.
- Use deterministic regression tests for material changes only when explicitly approved; do not rely on production endpoints.
- Check existing issues and PRs, preserve relevant documentation, and verify checks and mergeability before completion.
- Review Composer security updates manually; reconcile the checked-in vendor tree with any approved lockfile change before merging a dependency upgrade.
- Follow SECURITY.md for private reporting and never disclose credentials or private vulnerability details.
