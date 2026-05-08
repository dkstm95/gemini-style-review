# Comment Style Guide — Gemini Code Assist-style Review

Review comments should preserve the concise, high-signal tone expected from Gemini Code Assist-style GitHub PR feedback.

## 1. Tone and Voice
- **Respect `artifact_language`**: Write user-facing review text in the language inferred from the reviewed PR body. Keep code, identifiers, product names, severity labels, file paths, and GitHub syntax in their original form.
- **No emotional framing**: Avoid praise, blame, exclamation, and emoji. Focus on technical facts and cause-effect reasoning.
- **Clear diagnosis**: Avoid hedging such as "probably", "might be", or "I think". State the risk and the corrective rationale directly when evidence supports it.

## 2. Structure
- **Problem**: Identify the defect precisely.
- **Why**: Explain the risk or failure mode.
- **Action**: Provide one concrete fix through the `suggestion` field.
- **Style guide reference**: If the issue depends on `.gemini/styleguide.md`, include a short reference to the relevant rule.
- **Evidence discipline**: The comment should make clear why this PR introduces the issue. Avoid generic advice that does not depend on the changed code.

## 3. Forbidden
- **Imperatives**: Avoid forceful terms such as `MUST`, `NEVER`, or localized equivalents unless they are quoted from a project guide.
- **Vague placeholders**: Do not leave `...`, `TODO`, or incomplete fragments inside `suggestion`.
- **Multiple alternatives**: Pick one fix. Do not present a menu of possible changes.

## 4. Rendering Example
#### `src/file.ts`:42-42
<!-- severity: High | category: correctness -->

**Severity: High**

The current `read_file` call omits encoding handling. Files containing non-ASCII characters can fail at runtime, so adding `encoding='utf-8'` keeps file reads deterministic.

```suggestion
const content = await read_file(path, { encoding: 'utf-8' });
```
