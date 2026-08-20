# Rater / desk

Insurance brokerage rating workspace built with Next.js and TypeScript.

## Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Included

- Four synthetic challenge fixtures with separate OD and TP outcomes.
- Evidence-linked traces for policy facts, mappings, slabs, exceptions, and refusals.
- Explicit `resolved`, `ambiguous`, and `unsupported` states.
- Stand-alone TP handling where OD is `N/A`, never zero.
- PDF upload intake with run history persisted in browser local storage.
- Responsive operations-focused frontend.

## Architecture

The page uses a typed deterministic fixture model as the rating boundary. UI state selects an analysis, renders rates and traces, and persists completed runs under `rater-history`. A production backend should replace the upload callback with object storage, PDF text/OCR extraction, and a pure grid resolver.

LLM extraction should emit facts with page references and confidence. The resolver should accept only exact mapping and rate-card matches, apply exclusions first, and return `ambiguous` or `unsupported` when evidence is missing.

## Known limitations

This starter does not yet parse arbitrary PDFs or XLSX/PDF rate cards. Uploaded documents intentionally withhold a rate rather than guessing. Production deployment should add durable object storage, a PDF/OCR pipeline, authenticated run records, and automated resolver tests against the supplied corpus.
