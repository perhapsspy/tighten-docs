# Tighten Docs

[한국어](README.md) | [English](README.en.md)

## What does it fix?

Use `tighten-docs` for settled documentation where reader action, current rules, or ownership materially matter. It clarifies the current final state, removes traces of discarded decisions, and preserves necessary safety and operational conditions. Keep minor wording edits minor.

## Quick Start

**Install**

```bash
npx skills add perhapsspy/tighten-docs
```

Or copy `skills/tighten-docs` into your agent skills directory.

**Use**

```text
Use $tighten-docs to tighten this document against my last correction.

Use $tighten-docs to turn the removal request in this diff into actual deletion.

Use $tighten-docs while drafting this document so the prose starts concise and stays in the required language.

Use $tighten-docs on the README changed with this feature so it states only the current reader action directly.

Use $tighten-docs to review and delete every trace that preserves the removed hosted-mode decision as negation or a warning.

Use $tighten-docs to organize duplicate owners and stale routes across this README, design document, and runbook package.

Use $tighten-docs to review this migration documentation package without editing it, leading with issues and risks.
```

## Use When

- Drafting, revising or reviewing settled operational guidance, user documentation or a documentation package
- Current owners, entrypoints and reader routes conflict
- Discarded decisions persist as warnings, negation, exceptions or stale routes
- Reviewing necessary safety, approval and recovery conditions in operational guidance

## How it works

- Apply the latest correction directly to the final prose.
- Turn removal requests into actual deletion instead of warnings or workarounds.
- Ask whether a sentence would still be needed if the discarded option had never existed; if not, delete its denial, comparison, and rationale too.
- Separate current guidance from logs, drafts, and stale material.
- Keep one current answer for each decision or plan.
- Split only material with an independent use; keep a coherent contract or procedure together.
- Do not invent facts or policy that the source does not support.

## Support

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/perhapsspy)

## License

[MIT](LICENSE)
