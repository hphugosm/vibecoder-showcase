# Vibecoder — AI web orchestrator (showcase)

**Vibecoder** je interní CLI nástroj, který z textového zadání vygeneruje kompletní multi-page web — včetně plánu, architektury, obsahu, review a publikace. Tento repozitář ukazuje, **co nástroj umí a jak vypadají výstupy**; samotný orchestrator je privátní.

## Cíl

Zkrátit cestu „nápad → nasazený web" na jeden příkaz, se zachováním kvality: faktický obsah se zdroji, konzistentní design, dokumentace a deploy na GitHub Pages.

## Jak to funguje (vysoká úroveň)

Vícerolová pipeline: analýza workspace → volitelný research s ověřenými fakty → plánování → architektura → build stránek → přísná review → publikace. Speciální módy: faktický obsah se zdroji, hackathon mode (pitch podklady + demo scénář), update existujícího webu, Supabase integrace, delivery pack.

## Ukázky výstupů (live)

- 🔗 [Olomouc — multi-page web](https://hphugosm.github.io/copilot-direct-fastlane/) — factual mode, doladěno do produkce
- 🔗 [StudyFlow](https://github.com/hphugosm/studyflow-final-e2e-retry-20260409c) — hackathon/challenge mode (archiv)
- 🔗 [Karlův most — factual page](https://github.com/hphugosm/publikuj-aktu-ln-multi-page-web-o-karlov-most-na-20260408) (archiv)

## Výsledky

- 8+ kompletních webů vygenerovaných během jediného testovacího dne
- Produkční výstup: web o Olomouci (live na GitHub Pages)

## Lessons learned

- Review fáze („hard reviewer") odhalí většinu obsahových chyb ještě před publikací.
- Generované dokumentační artefakty patří do `docs/`, ne do root repa.
