# IDRM Posters — Integrated Disaster Response Management

> **These posters describe another product than the rest of this repository.** They show Integrated *Disaster
> Response* Management. The code and documents here are Identity Data & *Risk* Management, which only shares the
> initials: see [`../README.md`](../README.md).

The posters show the vision. The product as built differs in places (see [below](#what-changed-since-the-posters)).

This folder holds **35 posters** (as PNG images) that tell IDRM's story from concept to execution, organised into
**9 phases (0–8)**. Some posters span **multiple pages** — those are the `_0`, `_1` suffixes on the same poster
number (e.g. `..._poster_01_0.png` + `..._poster_01_1.png`). Filenames follow
`idrm_phase_<NN>_poster_<NN>_<page>.png`, so they sort in reading order.

---

## How to read them

Open them in phase order (0 → 8):

| Phase | Posters | Theme |
|---|---|---|
| **0 — Concept** | 01–04 | Vision, the problem, "why IDRM exists" |
| **1 — Foundation** | 05–08 | Scope, stakeholders, domains, the incident lifecycle & workflow |
| **2 — Architecture** | 09–16 | *What* IDRM is: system, layers, functional design, the modules, flows, evolution |
| **3 — Engineering** | 17–20 | *How* it's built: repository, standards, patterns, the technology stack |
| **4 — Data & maps** | 21–23 | The database, entities, and the GIS (geographic) layer |
| **5 — Security** | 24–25 | Security architecture and the threat model |
| **6 — Quality** | 26–27 | How we know it works: testing and CI/CD |
| **7 — Operations** | 28–30 | Running it: Ubuntu deployment, observability, disaster recovery |
| **8 — Organization & big picture** | 31–35 | Roles & ownership, the decision matrix, training paths, the roadmap, and the Big Picture (35) |

---

## What changed since the posters

The posters name many technologies as examples. The first version (MVP) is simpler:

- **Two apps, one database:** a public API (FastAPI) and a staff console (Flask), both on PostgreSQL with PostGIS;
  no microservices.
- **Redis is optional.** Sessions live in PostgreSQL. Uploaded files go to MinIO.

---

## Poster inventory (by phase)

- **Phase 0 — Concept:** `poster_01` (2 pages), `poster_02`, `poster_03`, `poster_04`
- **Phase 1 — Foundation:** `poster_05`, `poster_06`, `poster_07`, `poster_08`
- **Phase 2 — Architecture:** `poster_09` … `poster_16` (8 posters)
- **Phase 3 — Engineering:** `poster_17`, `poster_18` (2 pages), `poster_19`, `poster_20` (2 pages)
- **Phase 4 — Data & maps:** `poster_21`, `poster_22`, `poster_23` (2 pages)
- **Phase 5 — Security:** `poster_24` (2 pages), `poster_25`
- **Phase 6 — Quality:** `poster_26`, `poster_27`
- **Phase 7 — Operations:** `poster_28`, `poster_29`, `poster_30` (each 2 pages)
- **Phase 8 — Organization & big picture:** `poster_31` (2 pages), `poster_32`, `poster_33`, `poster_34`, `poster_35`

*44 image files · 35 posters · ~78 MB total.*
