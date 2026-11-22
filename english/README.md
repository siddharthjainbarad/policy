# EnglishAce question bank

`bank/v1/` holds EnglishAce's grammar questions as JSON, in the same format as `../examprep/` (one file per
chapter, plus `index.json`). It is exported from the app's repo with:

```
node tool/examprep_bank.mjs export <path to this repo> --topic english
```

The app ships the same questions inside the APK and does not download these yet. Edit questions in the app
repo (`topics/english/bank/...`), not here.
