# Packaging validation

| Check | Result | Evidence |
| --- | --- | --- |
| Agent Skills format | Passed | Parsed YAML frontmatter, matched the name to its directory, checked the description length and version, and matched the 877-byte body digest |
| Repository conventions | Passed | Added the skill entry to both indexes, added the Claude Code project symlink, and ran the repository's Markdown lint |
| skills CLI discovery | Passed | `npx --yes skills add . --list` with skills 1.9.1 listed semantic-reference among seven skills |
| Global installation | Passed | Copied the packaged SKILL.md temporarily to each client's user skill directory and verified the copied bytes |
| Codex explicit invocation | Passed | Codex CLI 0.172.0 read the installed SKILL.md after `$semantic-reference` and named the referenced options and step |
| Codex automatic selection | Observed once | With the same prompt and no skill name, Codex read the installed SKILL.md and produced self-contained references |
| Claude Code discovery | Passed | Claude Code 2.1.332 listed the skill and slash command in startup metadata |
| Claude Code explicit and automatic use | Unverified | Both runs reached client startup, then the expired login prevented generation |

The Codex runs also selected nihongo. The results show that the packaged skill can be selected in this environment.
They do not isolate its effect or estimate an automatic selection rate. The temporary user-scope copies were
removed after the runs.

## Smoke prompt

Use the prompt unchanged for automatic selection. For explicit invocation, prepend the skill name in the client's invocation syntax.

```text
次の比較をもとに、別の担当者が元の表なしで判断できる短い変更メモを書いてください。選択肢Aは日次バッチ配信、選択肢Bは即時配信です。手順2はMAの配信結果回収です。即時配信は後続に回し、手順2を先に実装します。
```

The Codex explicit run included “MAの配信結果回収（手順2）” and “即時配信の実装は後続に回す”.
The automatic run included the same step name and “即時配信（選択肢B）の実装は後続に回します”. In both cases the runtime tool trace confirmed a read of the installed skill body.

See the [Agent Skills specification](https://agentskills.io/specification) and the [Claude Code skill documentation](https://code.claude.com/docs/en/skills).
