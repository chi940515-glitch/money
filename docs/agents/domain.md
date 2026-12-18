# Domain Documentation

## Layout

This repository uses a single bounded context.

- Domain glossary: `GLOSSARY.md`
- Architecture decision records: `docs/adr/`

## Consumer rules

- Read `GLOSSARY.md` before changing domain behavior when it exists.
- Use canonical domain terms consistently in code, tests, issues, and documentation.
- Challenge ambiguous or conflicting terminology with the user.
- Read relevant ADRs before making architectural changes.
- Record significant architectural decisions as ADRs.
- Create domain documentation lazily when a term or decision has been established.

## Scope

The application is a personal cloud bookkeeping tool.
It manages income, expenses, categories, payment methods, budgets,
recurring transactions, statistics, synchronization, backups, and account settings.
