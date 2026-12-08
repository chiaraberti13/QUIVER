# Roadmap QUIVER (consolidata)

Questo file è il **punto canonico di pianificazione** al percorso previsto da `AGENTS.md` (`docs/ROADMAP.md`). Per evitare roadmap parallele e stato duplicato, QUIVER mantiene **due sorgenti operative già esistenti e verificate** a cui questo documento rimanda; non le sostituisce né ne ricopia lo stato.

Competenze di riferimento: [COMPETENZE.md](COMPETENZE.md). Design system: [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).

## Fonti operative (non duplicare)

| Sorgente | Ruolo | Lingua |
|---|---|---|
| [`../roadmap.md`](../roadmap.md) | Coda operativa dei task (fasi, dipendenze, gate umani, stato per task `todo`/`in_progress`/`in_review`/`blocked`/`done`) eseguita dalla routine di sviluppo | Inglese (routine di sviluppo) |
| [`../project.md`](../project.md) | Specifica di prodotto v3.2 (Parti A–H: prodotto, sicurezza, secure coding, legale/compliance, ingegneria, design system §52–§57, ruoli, delivery) | Inglese |
| [`adr/`](adr) | Architecture Decision Records (stack, hash canonico, storage, secure coding, design token, documentazione bilingue) | Inglese |

Lo **stato puntuale** delle attività vive esclusivamente in `roadmap.md`: lì vanno letti selezione del task, tentativi, gate approvati e avanzamento. Questo file consolida l'inquadramento e le verifiche differite trasversali.

## Classificazione del progetto

Progetto **parziale**: specifica di prodotto matura (v3.2) con implementazione allo **stadio di scaffold del monorepo** (cfr. `docs/presentation/development-status.md`). Distinguere sempre fondamenta esistenti da capacità pianificate; non dichiarare completato ciò che non è verificato.

## Fasi (sintesi da `roadmap.md`)

| Fase | Oggetto | Stato sintetico |
|---|---|---|
| P0 | Fondamenta, primitive sicure, CI (scaffold monorepo, lint/format, boundary, CI multi-OS, scanning, contracts, `safeExec`, `resolveWithin`, logging con redazione, URL/SSRF policy, config loader) | In corso — vedi task P0-T0xx in `roadmap.md` |
| Fasi successive | Vedi §2 «Phases» e §5 «Tasks» di `roadmap.md` | Pianificate — dipendenti da P0 |

## Verifiche differite trasversali (tracciamento qui)

| ID | Priorità | Stato | Criterio di chiusura |
|---|---|---|---|
| RM-DOC-01 | P1 | DONE | `docs/COMPETENZE.md` allineato allo standard permanente dell'ecosistema |
| RM-DOC-02 | P1 | DONE | `docs/DESIGN_SYSTEM.md` presente, identità allineata alla fonte canonica (COMPTIA DS v2) e a `project.md` Parte F |
| RM-DOC-03 | P1 | FEATURE_DONE | Questo `docs/ROADMAP.md` consolida le fonti senza duplicarne lo stato |
| RM-I18N-01 | P1 | PARTIAL | Parità IT/EN della documentazione pubblica (ADR 0004); codice/UI restano in inglese |
| RM-DS-01 | P2 | PARTIAL | Token e componenti del pacchetto `ui/` allineati ai valori canonici; gate di contrasto |
| RM-A11Y-01 | P2 | TODO | Audit WCAG 2.2 AA con evidenze riproducibili sui flussi UX (§56) |

## Ripresa

A ogni sessione: leggere `roadmap.md` per selezionare il task operativo; usare `project.md` come specifica; registrare qui solo le verifiche trasversali differite. Pubblicare ogni tranche verificata su `main` secondo il mandato, senza force push, verificando l'HEAD remoto. Non simulare l'approvazione dei gate umani (`legal-advisor`, `external-pentester`, `release-owner`).
