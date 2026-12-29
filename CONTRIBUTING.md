# Contributing to crxray

Most of the open work is adding detection rules. Each rule is small, has its own test, and doesn't need knowledge of the whole codebase.

## Setup

You need Node 22 or newer to run the tests.

```
git clone https://github.com/YOUR-USERNAME/crxray && cd crxray   # your fork
npm install
npm test
```

## Pick something to work on

1. Look through the [good first issues](https://github.com/jaydonchua8/crxray/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
2. Comment on the one you want so two people don't do the same work.
3. Found a missed risk or a false positive in a real extension? Open an issue with the smallest manifest or script that shows it.

## Where rules live

| To detect | Edit |
|---|---|
| Something in `manifest.json` | `manifestRules` in `src/rules/manifest.ts` |
| A risky permission | the `sensitive` map in `src/rules/manifest.ts` |
| A pattern in JavaScript | `analyzeScript` in `src/rules/code.ts` |
| A leaked key or token | `SECRET_PATTERNS` in `src/rules/code.ts` |
| A permission that is requested but unused | `PERMISSION_APIS` in `src/rules/permissions.ts` |

JavaScript rules run on tokens, not raw text, so they never match inside comments. In `analyzeScript`, `isP(i, "(")` checks for punctuation at a position and `isI(i, "name")` checks for an identifier. The `importScripts` check is a good one to copy.

## Write a rule

1. Add the check in `src/`. A finding looks like this:

   ```ts
   once({
     rule: "string-timer",
     severity: "medium",
     title: "Passes a code string to setTimeout()",
     detail: "Timers given a string evaluate it as code.",
     file, line: t.line,
   });
   ```

2. Add two tests in `test/rules.test.js`: one where the rule fires, and one with similar harmless code where it doesn't. Build the extension inside the test:

   ```js
   test("string timers are reported, function timers are not", () => {
     const scanJs = (js) => scan(loadExtension(writeTree(tempDir(), {
       "manifest.json": { manifest_version: 3, name: "T", version: "1", background: { service_worker: "sw.js" } },
       "sw.js": js,
     })));
     assert.ok(rules(scanJs('setTimeout("run()", 10);')).includes("string-timer"));
     assert.ok(!rules(scanJs("setTimeout(run, 10);")).includes("string-timer"));
   });
   ```

3. Run `npm test`.
4. Add the rule to the "What it checks" table in `README.md`.

### Severity

| Level | Use it for |
|---|---|
| high | remote code, leaked secrets, or access that could take over accounts |
| medium | powerful access that has legitimate uses |
| low | worth knowing, but not a risk by itself |

### Rules about rules

- False positives matter as much as missed risks. If a rule would fire on React, pdf.js or core-js, narrow it.
- No runtime dependencies.
- Never commit a real or real-looking secret, even in a test. Build it at runtime, like the existing secrets test does.
- Secrets must stay redacted in the output.

## Open a pull request

1. Keep it to one issue, and write `Closes #123` in the description.
2. Leave `dist/` out. `npm test` rebuilds it, so run `git restore dist && git clean -fd dist` before you commit. The maintainer rebuilds it after merging, which avoids merge conflicts.
3. Say what you tested. If you tried it on a real extension, mention which one.

By contributing, you agree that your work is released under the MIT License.
