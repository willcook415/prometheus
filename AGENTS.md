# Instructions for AI agents

These rules bind every AI agent working anywhere in this repository.

## Scope and authority

- Execute one defined task at a time. Obtain founder permission before expanding it. Stop at the requested review boundary.
- Preserve the approved mission, research agenda and architectural direction. Refer proposed changes to the founder. Report uncertainties, unresolved issues and deviations.
- Never fabricate research, sources, test outcomes, authorship or completed work. Never present AI-generated review as independent scientific validation.

## Branches and publication

- Treat `main` as the canonical public research record. The founding commit was the sole authorised exception to the rule against direct commits to `main`.
- Work on short-lived, purpose-specific local branches or in isolated worktrees. Keep unreviewed experiments local or in a separate private workspace. A remote development branch in this repository is public.
- Submit reviewed changes through pull requests. Obtain explicit founder authorisation before any push, merge, release publication or change to remote repository settings. Authorisation for one action does not extend to subsequent actions.
- Never rewrite published history or force-push without specific founder authorisation for that operation. The one-time founding reset confers no continuing permission.
- Treat publicly accessible issues, pull requests, branches and releases as publication surfaces. Check everything exposed there, including discussion text and attachments.

## Commits and repository hygiene

- Give each commit one coherent scientific, engineering or documentation purpose. Stage named files or selected changes deliberately. Inspect the complete staged diff for correctness, unrelated edits and sensitive information before committing.
- Use a concise, descriptive message that says what actually changed. Represent authorship and contributor involvement accurately.
- Exclude secrets, credentials, private records, restricted datasets, temporary outputs, debugging artefacts, agent transcripts, unnecessary binaries, generated clutter, caches, local environments and machine-specific configuration.
- Keep exploratory notes and internal planning outside the public repository. Add dependencies or infrastructure only when an actual requirement justifies them.

## Research provenance

- Follow the [methodology](METHODOLOGY.md). Preserve links between each claim, its source data, code revision and results. Keep protocols distinguishable from later observations and interpretations.
- Maintain reproducible, versioned research releases. Never silently alter published results. Link corrections and retractions to the affected version.
- Document material AI assistance. Preserve scientifically relevant negative findings, including those that complicate presentation.
