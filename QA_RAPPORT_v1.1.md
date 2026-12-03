# QA-rapport — ReolScan v1.1 Industrial Design
Dato: 2026-12-03. Grundlag: RC5.7 Trin A.

## Skel mellem automatiske tests og fysiske enheder
**Alt nedenfor er automatiske tests i Playwright/Chromium (headless, Linux) med emulerede viewports. Intet er testet på fysiske enheder.**

| Område (jf. opgaven) | Status | Hvordan |
|---|---|---|
| Mobilvisning / Tabletvisning / PC-visning | Simuleret ✔ | Viewports 390×844, 820×1100, 1280×800; forside uden scroll; skærmbilleder gennemset |
| iPhone / iPad / Android / Windows (rigtig hardware) | **IKKE testet** | Kræver fysiske enheder |
| Kamera / mikrofon | **IKKE testet fysisk** | Foto-flow testet med filer; tale-til-tekst er browserafhængig |
| PDF | Automatisk ✔ | Genereret og gennemset visuelt (skadesider, ramme "Anbefalet handling", tabel, fotobilag) |
| Fildeling | Simuleret ✔ / **fysisk ikke testet** | `navigator.canShare/share` erstattet af test-stub: fil = `File`, type application/pdf, starter med %PDF-, ingen mailto; fallback-download ved manglende understøttelse |
| Backup og import | Automatisk ✔ | RC5.6-suiterne (62–66) uændret grønne |
| Historik / eksisterende kundedata | Automatisk ✔ | Test 71 (RC5.6→v1.1 kompatibilitet, lukkede rapporter låst, RC5.6 kan læse data) |
| Offline-funktionalitet | Delvist | Service worker uændret (nyt cache-navn); ikoner/illustrationer er inline. Ægte flytilstand på enhed **ikke** testet |

## Resultater (seneste fulde kørsel)
| Test | Indhold | PASS | FAIL |
|---|---|---|---|
| 80 (ny) | palette, forside, 01–18, status, fremdrift, skadekort, illustrationer, ingen emoji, Del PDF som fil, fallback | 22 | 0 |
| 70 | Trin A hovedflow (kontrol pr. reol/gruppe) | 26 | 0 |
| 71 | RC5.6↔RC5.7/v1.1 kompatibilitet | 7 | 0 |
| 72 | klik-flow PC/tablet/mobil + generel PDF | 16 | 0 |
| 62–66 | RC5.6 datasikkerhed (IndexedDB, lås, arkiv, backup, restore, flere faner) | 11/13/21/10/2 | 0 |
| x55, x60 | RC5.5-funktioner (foto/PDF/mail m.m.) | 18 / 67 | 0 |
| x56 | RC5.5 funktioner | 101 | 1 (kendt: "Ulæseligt foto"-fixture, fejler også i RC5.6) |
| x59 | konklusion/udkast | 25–26 | 0–1 (ustabil testfixture, der ændrer et låst eftersyn; bestod ved gentagelse) |
| x61 | layout | 15 | 3 (forventet: tester gamle farve #00305F) |

## Krav → verificering
- Palette (6 CSS-variabler) ✔ test 80 · Emoji → SVG (ingen emoji tilbage på forside, rapporter, åbne eftersyn, nyt eftersyn) ✔ · ingen eksterne ikon-requests ✔
- 18 kontrolpunkter 01–18, alle "Ikke kontrolleret" som udgangspunkt (ingen auto-godkendelse) ✔ · statusser og fremdrift ✔
- Illustration uden ekstra klik (13 af 18 punkter + arbejdsskærm) ✔ · komplet mærket illustration i Faglig hjælp ✔
- Skadekort med risikosymbol, reg.nr., reol/placering, skadetype, beskrivelse, risikoklasse, ramme "Anbefalet handling" (farve + tekst + symbol) ✔ (app + PDF)
- Del PDF deler faktisk PDF-fil; ingen "sendt"-bekræftelse ✔ (simuleret)
- Ingen ændring af risikoklassificering/grænseværdier/anbefalingstekster ✔ (tekster genbrugt uændret)

Eksempel-PDF: RAPPORT_v1.1_eksempel.pdf. Skærmbilleder: mobil/tablet/PC.
