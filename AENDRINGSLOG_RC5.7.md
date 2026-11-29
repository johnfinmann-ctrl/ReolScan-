# Ændringslog RC5.7 — TRIN A: Kontrol pr. reol / reolgruppe
Bygger på den testede RC5.6 (uændret fallback). Alle RC5.6-datasikkerhedsfunktioner er bevaret. Trin B (arkivpakke/ZIP), C (afslutningsside, delvist eftersyn) og D (simulationsprøve) er IKKE udført endnu.

## Nyt
- **Kontrol pr. reol** (under Skader): vælg reol → de 18 kontrolpunkter for netop den reol: OK / Afvigelse / Ikke relevant. "Ikke kontrolleret" er standard. "Næste reol ›" hopper til næste reol med manglende kontrol.
- **Eftersynsbar** viser kunde, hal, aktuel reol og næste kontrolpunkt for den valgte reol.
- **Afvigelse → "＋ Registrér skade"** åbner skaderegistrering med reolnummer og kontrolpunkt forvalgt. Skade på enkelt reol gemmes individuelt (foto, reolnummer, risikoklasse).
- **Tidligere skader på valgt reol**: dato, rapportnummer, beskrivelse, risikoklasse, fotos, udbedringsstatus. "＋ Ny observation af denne skade" opretter en NY registrering med henvisning; den gamle ændres aldrig, og godkendelser overføres ikke.
- **Gruppekontrol ("Kontrollér flere reoler samlet")**: inspektøren vælger selv de reoler (ingen forvalgt, ingen automatisk gruppering efter hal/type), markerer punkter (kun OK / Ikke relevant — afvigelser registreres altid pr. reol) og bekræfter udtrykkeligt de nævnte reolnumre. Kun de valgte reoler berøres. Eksisterende individuelle markeringer overskrives ikke. Gruppen dokumenteres med reolnumre i appen og PDF.
- **PDF**: ny sektion "Kontrol pr. reol" med tabel (reol, hal, kontrolform, OK, afvigelser, ikke relevant, ikke kontrolleret), afvigelser og ikke-kontrollerede punkter pr. reol, gruppekontroller og tydelig advarsel om reoler, der ikke er kontrolleret. Resten af rapportdesignet er uændret.
- **Status**: "🌐 Synkroniseret" erstattet af "💾 Gemt lokalt".

## Datamodel (additiv)
`insp.ctrlMode` ('reol' | 'generel'), `insp.reolChecks[reolId][punkt] = {v, src:'individuel'|'gruppe', g, at}`, `insp.checkGroups[]`. Gammel `insp.checklist` (RC5.5/RC5.6) er bevaret og vises uændret for eftersyn i 'generel'-tilstand.
## Migration
- Afsluttede eftersyn: røres ikke (låst; ingen felter tilføjes).
- Åbne eftersyn med eksisterende generel kontrol: forbliver 'generel' (gammel kontrolliste og PDF uændret). Åbne uden kontrolregistrering: skifter til kontrol pr. reol. Der konverteres aldrig automatisk generel kontrol til "alle reoler kontrolleret".
- Samme IndexedDB som RC5.6; RC5.6 kan stadig åbne data skrevet af RC5.7 (testet).
## Mindre justeringer
- Toast blokerer ikke længere tryk (pointer-events:none). Gemning starter straks efter en ændring (før 250 ms forsinkelse) for at mindske risiko ved hurtig genindlæsning/lukning.
- Service-worker-cache `reolscan-rc57-v1` (automatisk opdatering).
