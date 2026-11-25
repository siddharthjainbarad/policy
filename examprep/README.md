# Competitive Exams Prep question bank

`bank/v1/` holds the app's questions as JSON, one file per chapter (`<subject>/<chapter>.json`) and an
`index.json` with counts. It is exported from the app's repo with:

```
node tool/examprep_bank.mjs export <path to this repo>
```

The app ships the same questions inside the APK. These files are here so new questions can later be added
without a Play Store release (the app does not download them yet).

Each concept holds a list of items of three kinds:

- `fixed`: a hand-written question: `q`, options `o`, answer index `a`, solution `steps`.
- `template`: one question with variables (`vars`), an `answer` formula and `wrong` formulas, giving unlimited questions.
- `gen`: a pointer to a generator in the app (`gen`, optional `opt`), also unlimited.

To add questions, edit the concept's JSON in the app repo (`topics/examprep/bank/...`); give hand-added items
an id starting with `x.` so rebuilding the chapter keeps them. Then run `node tool/examprep_bank.mjs check`
before exporting.
