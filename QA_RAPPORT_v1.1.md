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


# SLUT-QA (2026-12-04)
Alle tests er automatiske (Playwright/Chromium). Fysiske enheder: se TESTGUIDE_v1.1.md.

## 1. mailto
Eneste brugertilgængelige mailto-knap fjernet. Test 81/A1: ingen `mailto:`-link eller -knap i Send-dialogen eller på forside, rapporter, åbne eftersyn, nyt eftersyn, System, Mailopsætning og Påmindelser. Funktionen `fhSendMailto` findes kun som hvilende kode uden indgang. Tilbage i Send-dialogen: Vis rapport, Del PDF (fil, når enheden kan), Kun download PDF, mailudkast som .eml-**fil** og "Jeg har sendt rapporten" (kun ved inspektørens egen bekræftelse). .eml er ikke mailto; fjernes på ønske.

## 2. Datasikkerhed fra RC5.6 (uændret kode, alle tests grønne)
| Funktion | Dækket af | Resultat |
|---|---|---|
| IndexedDB (inkl. migration, original localStorage urørt) | test 62 | 11/11 |
| Automatisk lagring, verificeret, stort datasæt (44 MB/265 fotos), fyldt lager, to faner | test 65 | 10/10 |
| Rapportlåsning, revisioner, aldrig genbrugte rapportnumre, PDF-arkiv (SHA-256) | test 63 | 13/13 |
| Beskyttelse mod utilsigtet sletning (slettet eftersyn → arkiv-PDF bevaret; overskrivning af arkiv afvist; låst eftersyn gendannes ved manipulation) | test 63, 64 | grøn |
| Backup (verificeret fil, kontrolsum, afvisning af manipuleret fil), import/gendannelse (flet/erstat, sikkerhedskopi før gendannelse, bit-identiske PDF'er) | test 64 | 21/21 |
| Bevarelse af billeder og fotobilag | test 62 (22 fotos), 64, 81/C3, x56/x60 | grøn |
**Bemærk:** "ZIP-arkiv" findes ikke i RC5.6/v1.1 — det er Trin B. RC5.6 har PDF-arkiv i IndexedDB og en samlet backupfil (JSON).

## 3. De tre testafvigelser
| Test | Årsag | Produktfejl? |
|---|---|---|
| x61 "farver #00305F" | Testen forventede den gamle knapfarve. Ny palette er #102D46. Testen opdateret → 18/18 grønne. | Nej |
| x56 "Ulæseligt foto" | Testen tilføjer en skade med ødelagt foto til et **afsluttet** (låst) eftersyn; låsen kasserer ændringen, og PDF'en er den arkiverede original. Funktionen virker på åbne eftersyn: test 66 og test 81/B1 grønne. Fejlede også i RC5.6. | Nej |
| x59 "UDKAST uden godkendt konklusion" | Testen nulstiller konklusionen på et **afsluttet** eftersyn; PDF'en er den arkiverede original (med godkendt konklusion) — derfor ingen UDKAST. Resultatet var ustabilt, fordi låsens gendannelse er asynkron. UDKAST-funktionen virker på åbne eftersyn: test 81/B2 grønt. | Nej |

## 4. PDF-fuldstændighed (test 81/C, 8 sider, 4 fotos)
Kunde, adresse, rapportnummer, inspektør; begge skader med reol, placering, type, beskrivelse, risiko (RØD/GUL), ramme "ANBEFALET HANDLING"; alle fotos med billedtekster; målinger; kontrol pr. reol (OK/afvigelse/ikke relevant/ikke kontrolleret); inspektørens konklusion og samlede vurdering; sidetal. Åbent eftersyn uden godkendt konklusion giver UDKAST; ulæseligt foto giver advarsel.

## 5. Ingen automatisk godkendelse (test 81/D)
Nyt eftersyn: ingen markeringer. Markering af ét punkt rører ikke andre reoler/punkter. Skade, ny reol, afslutning og (manglende) gruppering tilføjer aldrig markeringer. Gruppekontrol kræver inspektørens eget valg og bekræftelse (test 70).

## 6. Opdatering bevarer data (test 81/E, 71)
RC5.6-data → v1.1: kunder, afsluttet rapport (nr., fotos, målinger, konklusion, arkiv-PDF), igangværende eftersyn (fotos, målinger, kontrolliste) uændret og kan fortsættes; ingen tab; RC5.6 kan stadig læse data skrevet af v1.1.

## 7. GitHub
Ingen ændring af GitHub, URL eller filnavne. Pakken erstatter filerne i samme mappe (index.html, sw.js, dokumentation).


# FASTFRYSNING v1.1 (2026-12-07)
Ændringer i denne omgang (kun de bestilte): (a) .eml ligger under "Avancerede delingsfunktioner"; (b) manuel bekræftelse registrerer dato, tidspunkt og inspektør med status "Manuelt bekræftet afsendt" (ikke automatisk verificeret levering). Ingen designændringer, ingen nye funktioner, ingen faglige ændringer.

## Rettelse af tidligere QA-udsagn (ærlig note)
De ældre RC5.5-suiter x55, x56, x59 og x60 pegede ved en fejl på RC5.6-mappen og ikke på v1.1, da jeg tidligere skrev, at de var grønne. De er nu kørt mod v1.1 og sammenlignet med RC5.7 Trin A som reference:
| Suite | v1.1 | RC5.7 Trin A (reference) | Vurdering |
|---|---|---|---|
| x55 (RC5.5 kontrolliste) | 16 ✔ / 2 ✘ | 16 / 2 | Identisk. Testen forventer den gamle generelle kontrolliste på et eftersyn i "kontrol pr. reol". Dokumenteret Trin A-ændring |
| x56 (foto/mail) | 98 ✔ / 1 ✘ | 72 ✔ / 1 ✘ (stoppede ved mailto-test) | 1 kendt fixture (ulæseligt foto på låst eftersyn). Mailto-tests erstattet af "ingen mailto" |
| x59 (konklusion) | 26 ✔ / 0 ✘ | — | Grøn |
| x60 (layout/forside) | 58 ✔ / 9 ✘ | 58 ✔ / 9 ✘ | Identisk. De 9 forventer "0/18"-bar og "kontrolliste (18)" i PDF; v1.1 viser per-reol (0/36) og tabel. Dokumenteret Trin A-ændring, ikke ny afvigelse |
| x61 (layout) | 18 ✔ / 0 ✘ | — | Grøn (ny palette) |
Test-selectors med emoji (`text=📧 …`) er opdateret, da emoji nu er SVG-ikoner.

## Nye/øvrige tests (alle grønne)
test 70 (26), 71 (7), 72 (16), 62 (11), 63 (13), 64 (21), 65 (10), 66 (2), 80 (22), 81 (25), **82 (12, ny)**.
Test 82: service worker (RC5.6-SW/-cache → v1.1; gamle caches fjernes; kun `reolscan-v11-v1` tilbage; data i IndexedDB bevaret; offline-start fra cache), .eml under Avancerede delingsfunktioner, manuel bekræftelse (status, dato+tid, ISO-tid, inspektør; består genindlæsning; ikke registreret før bekræftelse).

## Service worker / cache
Netværk-først for appen (altid nyeste version online, cache offline), `skipWaiting` + `clients.claim`, gamle caches slettes ved aktivering. Ingen manuel opdatering nødvendig.

## Ikke testet
Fysiske iPhone/iPad/Android/Windows, rigtig delingsdialog, kamera, mikrofon, ægte flytilstand på enhed (se TESTGUIDE_v1.1.md).
