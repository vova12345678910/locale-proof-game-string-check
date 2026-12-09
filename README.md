# Locale Proof Game String Check

[Try the free JSON localization checker in your browser](https://locale-proof-game-localization.peakedart9.chatgpt.site/). Select **Try sample strings** to see a broken score placeholder and an empty pause label. Your own files are processed locally.

Compare two JSON game locales during a build. Detect missing or extra keys, empty translations, leaf type changes and mismatched brace or printf placeholders. The files stay on the runner. Requires Bash and Node.js 18 or later. ICU plural expressions are outside the supported grammar.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: vova12345678910/locale-proof-game-string-check@v1.0.0
    with:
      source: locales/en.json
      translation: locales/fr.json
```

A clean comparison exits with status 0. Findings exit with status 1. Invalid inputs exit with status 2.

## Batch QA for a studio release

Review the [sample JSON findings](https://locale-proof-game-localization.peakedart9.chatgpt.site/sample-report.json) or [sample JUnit report](https://locale-proof-game-localization.peakedart9.chatgpt.site/sample-junit.xml) from the paid runner.

**Included sample guarantee.** With Node.js 18 or later, the Studio batch runner reports a placeholder mismatch at `/hud/score` and an empty label at `/hud/pause` in the included French fixture. It exits 1 and writes JSON and JUnit reports.

[Locale Proof Studio](https://app.lava.top/products/07777724-8cd8-4059-9c74-f0b96ce79dcd) includes offline browser checks, a batch runner and JSON and JUnit reports for one studio. The perpetual internal-use team license costs $39.
