# gemini-style-review

`gemini-style-review` is a local PR review skill that approximates the review behavior of Gemini Code Assist on GitHub without using the GitHub App/bot quota. It reads PR metadata, diffs, `.gemini/config.yaml`, `.gemini/styleguide.md`, and repository context to infer PR intent, inspect affected contracts, and produce high-signal review findings with commit-ready suggestions.

This project is unofficial and is not affiliated with Google or Gemini Code Assist.

## What It Does

- Reviews GitHub pull requests locally through an agent/skill workflow.
- Uses PR title, body, diff, changed files, discussion context, and repository references to infer intent.
- Applies Gemini Code Assist-style review categories:
  - `correctness`
  - `efficiency`
  - `maintainability`
  - `security`
  - `miscellaneous`
- Respects `.gemini/config.yaml` and `.gemini/styleguide.md` when present.
- Excludes `.github/workflows/**` from summaries, comments, and suggestions.
- Produces GitHub-style inline comments with severity, category, feedback, and `suggestion` blocks.
- Keeps local file edits opt-in through an explicit apply flow.

## Repository Layout

```text
.
├── README.md
├── SKILL.md
├── agents/
│   └── gemini-style-reviewer.md
└── references/
    ├── comment-template.md
    └── review-categories.md
```

## Upload Through GitHub UI

1. Open `https://github.com/dkstm95/gemini-style-review`.
2. Click `Add file` -> `Upload files`.
3. Upload the contents of this folder, preserving the folder structure:
   - `README.md`
   - `SKILL.md`
   - `agents/gemini-style-reviewer.md`
   - `references/comment-template.md`
   - `references/review-categories.md`
4. Commit the upload in GitHub.

If GitHub's upload UI does not preserve nested folders in your browser, create the folders manually through `Add file` -> `Create new file` using paths like `agents/gemini-style-reviewer.md`, then paste the file content.

## Usage

Use the skill in a local repository that has a GitHub pull request and an authenticated GitHub CLI session.

```text
/gemini-style-review 123
```

or, for the PR associated with the current branch:

```text
/gemini-style-review
```

The skill also documents `/gemini review` as a compatible invocation target for local runtimes that support that trigger.

## Options

```text
/gemini-style-review [PR number] [--lang <language>] [--deep] [--apply]
```

- `[PR number]`: Optional. When omitted, the workflow should use the PR associated with the current local branch.
- `--lang <language>`: Fallback language override. User-facing output should use the reviewed PR body language whenever it can be inferred.
- `--deep`: Expands context retrieval by broadening reference searches and checking adjacent docs, tests, mocks, and comparable local patterns.
- `--apply`: Opt-in local application of approved suggestions. The workflow should verify local safety guards before editing files.

## Expected Local Configuration

The reviewed repository may include Gemini Code Assist-style configuration:

```text
.gemini/config.yaml
.gemini/styleguide.md
```

Default review config when `.gemini/config.yaml` is absent:

```yaml
code_review:
  disable: false
  comment_severity_threshold: MEDIUM
  max_review_comments: -1
ignore_patterns: []
```

## Requirements

- A local git worktree.
- Authenticated GitHub CLI (`gh`).
- A runtime that can load Markdown skills and subagents.
- A runtime-compatible agent mechanism for `agents/gemini-style-reviewer.md`.

The source skill was originally authored for a Claude Code-compatible plugin/skill runtime. Other runtimes may need path, model alias, tool name, and edit primitive adjustments.

## Safety Boundaries

- Does not post review comments to GitHub.
- Does not mutate remote PR state.
- Does not edit local files unless the apply flow is explicitly requested.
- Requires review comments to target modified PR lines and include concrete suggestions.

## Files To Copy

For convenience, the complete upload set is:

```text
README.md
SKILL.md
agents/gemini-style-reviewer.md
references/comment-template.md
references/review-categories.md
```
