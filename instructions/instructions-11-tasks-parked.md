# Parked tasks

> **Scope:** what would have to be done before this product is used.  
> **Owner of:** tasks TG-52, TG-54 and TG-55.  
> **See also:** [open tasks](instructions-10-tasks-index.md) · [finished tasks](instructions-90-done-index.md)

**This repository is public.** So the cards only say what the task is. The details are in the private `idrm-mvp`, file
`instructions/instructions-95-done-documents-and-folders.md`. Keep it that way.

### TG-52 Make the test suite run

Most tests need repair. Recommended: test on a PostgreSQL database whose name ends in `_test`.

- **Read:** `tests/conftest.py` · `docs/12-testing-guide.md`
- **Done when:** `make test` gives a real pass or fail for every test.

### TG-54 Match permissions and sign-in to the documents

The rules in the code do not match `docs/11-security-and-compliance.md`. Do this before any use with real data.

- **Read:** the full card in `idrm-mvp` · `docs/11-security-and-compliance.md`
- **Done when:** there is one test for each row of the permission table, and tests for sign-in.

### TG-55 Match the remaining documents to the code

Some documented settings and answers are not built.

- **Read:** the full card in `idrm-mvp`
- **Done when:** each item is either built or removed from the documents.
