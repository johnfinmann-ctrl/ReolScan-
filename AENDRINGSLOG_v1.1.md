# Ændringslog — ReolScan v1.1 Industrial Design
Bygget oven på RC5.7 Trin A (kontrol pr. reol/reolgruppe). Primært en designopdatering — ingen ændring af risikoklassificering, grænseværdier eller faglige anbefalinger. Alle 18 kontrolpunkter, kontrol pr. reol, gruppekontrol, kundedata, historik, låste rapporter, backup/restore og PDF-arkiv er bevaret.
Rollback: ReolScan_RC5.6.zip (godkendt) og ReolScan_RC5.7_trinA.zip. Samme IndexedDB-database (`reolscan_rc56`) — ingen datamigrering, ingen nulstilling af data eller PIN-koder. GitHub er IKKE opdateret.

## Design
- Farvepalette: marine #102D46, sekundær #194355, lys baggrund #F5F7FA, hvid, risiko grøn #25834F / gul #EFA12C / rød #C93636. Reoler A/S-logo uændret. Ingen bølger/animationer.
- Emoji erstattet af ensartede SVG-ikoner (Lucide-stil, indlejret i filen — ingen internetafhængighed): start/fortsæt eftersyn, rapporter, kamera, mikrofon, kunde, lagertegning, PDF, download, deling, backup, import, eksport, sikkerhed, system m.fl.
- Forside: Start reoleftersyn / Fortsæt eftersyn / Eftersynsrapporter, System diskret nederst. Alle primære knapper synlige uden scroll på mobil, tablet og PC.
- 18 kontrolpunkter: nummerering 01–18, korte overskrifter, statusikon + tekst (Kontrolleret – OK / Afvigelse – skade registreret|ikke registreret endnu / Ikke relevant / Ikke kontrolleret), visuel fremdriftslinje pr. reol. Intet markeres automatisk.
- Isometriske SVG-illustrationer af pallereol (stolper, vanger, sikringstappe, diagonal- og horisontalafstivning, fodplader, gulvforankring, påkørselsværn, belastningsskilt, rygnet). Relevant komponent fremhæves i kontrastfarve ved 13 reolrelaterede kontrolpunkter og på arbejdsskærmen ud fra valgt skadetype/kontrolpunkt — ingen ekstra klik. Komplet mærket illustration under Faglig hjælp. Alle er mærket "vejledende — erstatter ikke inspektørens faglige vurdering".
- Skadekort (app): risikosymbol (farve + form + tegn), registreringsnummer S01…, reol og placering, skadetype, foto, beskrivelse, risikoklasse samt særskilt ramme "Anbefalet handling" i risikofarve med tekst og symbol.
- PDF: skadesiden har samme princip (risikobadge med symbol, Reg.nr., placering, skadetype, beskrivelse, ramme "ANBEFALET HANDLING" i risikofarve). Hvid baggrund, sidehoved, sidetal og fotobilag (store billeder) uændret. Kontrol pr. reol-tabel uændret.

## Rettelse: Del PDF
`sharePDF` delte tidligere kun tekst. Nu: PDF → Blob → File → `navigator.canShare({files})` → `navigator.share({files})`. Understøttes fildeling ikke (eller fejler den), downloades PDF'en. Ingen mailto. Ingen bekræftelse af "sendt": ved gennemført deling vises "det er IKKE bekræftet, at rapporten er modtaget".
(Den separate "Send rapport"-flade fra RC5.5 med eksplicit "Jeg har sendt rapporten"-bekræftelse og mailto-/.eml-reserve er uændret bevaret og tydeligt mærket "ikke vedhæftet/ikke sendt".)

## System og administration
- Mailopsætning/påmindelser: tekster og etiketter ændret, så der ikke gives indtryk af aktiv automatisk afsendelse ("Beregnet – IKKE sendt", "Autosend (ingen virkning endnu)"). Kun tekst — ingen funktion fjernet.
- Version vist som "ReolScan v1.1 – Industrial Design". Service-worker-cache `reolscan-v11-v1` (opdateres automatisk).
- Emoji i placeholders og <option> fjernet (kan ikke rumme SVG).

## Slutkvalitetssikring (2026-12-04) — ingen nye funktioner, ingen faglige ændringer
- Fjernet den eneste brugertilgængelige mailto-knap ("Download PDF og åbn e-mailprogram") i "Send rapport". Funktionen `fhSendMailto` findes som hvilende kode uden indgang i brugerfladen. Tilbage: Del PDF (fil), Download PDF, mailudkast som .eml-fil (en fil, ikke et mailto-link; kan fjernes, hvis det ønskes) og "Jeg har sendt rapporten" (kun ved inspektørens egen bekræftelse).
- Datasikkerhed (RC5.6) verificeret uændret, se QA_RAPPORT_v1.1.md. "ZIP-arkiv" er ikke en RC5.6-funktion, men Trin B.
- De tre testafvigelser er gennemgået: ingen reelle produktfejl, se QA_RAPPORT_v1.1.md.
- Testguide tilføjet (TESTGUIDE_v1.1.md).

## Fastfrysning (2026-12-07)
- .eml-mailudkast flyttet under "Avancerede delingsfunktioner" (sekundær mulighed).
- "Jeg har sendt rapporten" registrerer nu dato, tidspunkt (også ISO-tid) og inspektør; status "Manuelt bekræftet afsendt" med tekst om, at det ikke er automatisk verificeret levering. Ældre poster med status "sendt (bekræftet af inspektør)" vises stadig korrekt.
- Dokumenter tilføjet: OPDATERING_OG_BACKUP_v1.1.md, BASELINE_v1.1_FASTFROSSET.md.
