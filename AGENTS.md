# Instructions for AI agents

These rules bind every AI agent working anywhere in this repository.

## Scope and authority

- Execute one defined task at a time. Obtain founder permission before expanding it. Stop at the requested review boundary.
- Before modifying files, read all applicable agent instructions. Verify the repository identity, remote URL, current branch, working tree and canonical history against current remote `main`. Never discard, overwrite or incorporate unrelated user changes.
- Preserve the approved mission, research agenda and architectural direction. Refer proposed changes to the founder. Report uncertainties, unresolved issues and deviations.
- Obtain founder approval for changes to the charter, scientific standards or agent governance.
- Never fabricate research, sources, test outcomes, authorship or completed work. Never present AI-generated review as independent scientific validation.

## Branches and publication

- Treat `main` as the canonical public research record. The founding commit was the sole authorised exception to the rule against direct commits to `main`.
- Work on short-lived, purpose-specific local branches descended from the current canonical history, including in isolated worktrees. Name branches `<type>/<short-description>`, using an appropriate type such as `docs`, `research`, `feat`, `fix`, `test` or `refactor`. Keep unreviewed experiments local or in a separate private workspace. A remote development branch in this repository is public.
- Submit reviewed changes through pull requests. Obtain explicit founder authorisation before any push, opening a public pull request, merging, publishing a release or changing remote repository settings. Authorisation for one action does not extend to subsequent actions.
- In each pull request, describe its purpose, changed files, validation results, unresolved limitations and relevant scientific implications. Squash merge into `main` in accordance with repository settings. Delete merged development branches where appropriate.
- Never bypass, disable or weaken repository protections without explicit founder approval.
- Never rewrite published history or force-push without specific founder authorisation for that operation. The one-time founding reset confers no continuing permission.
- Treat publicly accessible issues, pull requests, branches and releases as publication surfaces. Check everything exposed there, including discussion text and attachments.

## Commits and repository hygiene

- Give each commit one coherent scientific, engineering or documentation purpose. Stage named files or selected changes deliberately. Before committing, inspect the complete staged and unstaged diffs and check untracked files. Verify correctness and confirm that every changed file belongs to the authorised task.
- Run relevant tests, reproducibility checks or documentation validation and `git diff --check`. Check staged changes with `git diff --cached --check`. Report unavailable checks explicitly.
- Use a concise, descriptive message that says what actually changed. Represent authorship and contributor involvement accurately.
- Before committing, check for and exclude secrets, credentials, confidential information, private records, restricted datasets, temporary outputs, debugging artefacts, agent transcripts, unnecessary binaries, unintended generated artefacts, caches, local environments and machine-specific configuration.
- Keep exploratory notes and internal planning outside the public repository. Add CI, automation, dependencies or infrastructure only when an actual research or engineering requirement justifies them.
- Give GitHub Actions workflows only the permissions they need. Pin external actions to reviewed full-length commit SHAs. Never expose private experimental artefacts in CI logs, caches or workflow uploads.

## Research provenance

- Follow the [methodology](METHODOLOGY.md). Preserve links between each claim, its source data, code revision and results. Keep protocols distinguishable from later observations and interpretations.
- Maintain reproducible, versioned research releases. Never silently alter published results. Link corrections and retractions to the affected version.
- Document material AI assistance. Preserve scientifically relevant negative findings, including those that complicate presentation.

## Intellectual property and licensing

- Check ownership, permissions, third-party terms and relevant academic publication agreements before incorporating or releasing material. Obtain authorisation before using confidential employer, contractor or university-owned material.
- Apply the [licensing policy](README.md#licensing). Changes and exceptions require explicit founder approval. Use appropriate SPDX identifiers for future software and individually licensed artefacts where practical. Preserve required upstream copyright, attribution and licence notices.
- Record each dataset’s provenance and licensing terms at release. Complete responsible publication review before openly licensing sensitive research. Never assume that removing a published artefact revokes permissions already granted under its licence.

## Completion reporting

- For each task, report the exact files changed, meaningful decisions, validation performed, remaining limitations and local Git state. State which work is complete locally and which actions the founder has approved for public release.
