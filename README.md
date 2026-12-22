# Turnline — LAX Ground Control

Independent ground-operations training prototype, using fictional data only.

## Local development

Serve `dist/` with any static HTTP server. No dependency installation or build is needed.

```
node --test test/model.test.cjs
node --check dist/app.js
```

The interface uses self-hosted DM Sans and Manrope under their bundled SIL Open Font Licenses.

## Scope and limitations

The app supports simulated flight selection, flight-specific boarding scans, readiness validation, staff assignment, briefings, incidents, baggage cases and local activity export. State is stored in browser localStorage. It is not a shared, authenticated operational database, and the local activity log is not tamper-proof. It must not be used for actual boarding, eligibility, safety, or departure decisions. A production implementation would require airport and airline approval, authenticated roles, atomic server-side transactions, durable records, privacy review, integration authorization, and end-to-end testing.
