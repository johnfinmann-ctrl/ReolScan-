# ReolScan RC5.7 – Sikker opbevaring af eftersyn og rapporter

**Vigtigt, læs først:** RC5.7 beskytter data **lokalt på enheden** og gør det let at tage verificerede backupfiler.
**Automatisk ekstern backup er IKKE etableret i denne version.** Mister eller nulstiller man enheden/browseren,
kan data kun gendannes fra en backupfil, som inspektøren selv har gemt uden for enheden (fx virksomhedens OneDrive).
Appen lover derfor ikke fuld datasikkerhed – kun at en afsluttet rapport ikke forsvinder eller ændres ved almindelige brugerfejl i appen.

## 1. Lagring
- Data ligger nu i **IndexedDB** (`reolscan_rc56`), ikke i én localStorage-nøgle på ca. 5 MB. Testet med 44 MB / 265 fotos.
- Hvert eftersyn er sin egen post; hver gemning **læses tilbage og sammenlignes**, før appen siger "gemt".
- Ved fejl (fx fyldt lager) vises en rød advarsel "DATA ER IKKE GEMT"; ændringerne bevares i hukommelsen og gemmes, så snart det igen er muligt.
- Appen beder om "persistent lager" (`navigator.storage.persist()`); resultatet vises i System. Enheden kan afslå.

## 2. Migration fra RC5.5
1. Første start læser det gamle localStorage-data.
2. En **kopi gemmes og verificeres** (SHA-256 læst tilbage) som intern kopi "foer-migration".
3. Data skrives til IndexedDB og **læses tilbage og sammenlignes** (antal, indhold).
4. Det oprindelige localStorage-data **slettes aldrig** af appen. Fejler et trin, bruges det gamle lager uændret og en advarsel vises.
5. Efter migration vises "Backup mangler", til der er hentet en backupfil.

## 3. Beskyttelse mod tab og ændring
- **Afsluttede eftersyn er låst.** Ved afslutning gemmes en uforanderlig original (fingeraftryk + kopi). Forsøg på at slette/ændre afvises; sker en ændring alligevel (fx fejl), **gendannes originalen automatisk**.
- **Rettelser = ny revision** (knappen "Opret revision" i rapportlisten/afslutningsskærmen). Årsag er obligatorisk. Revisionen får nyt nummer (`RS-2026-0007-R2`); originalen og dens PDF forbliver uændret.
- **Unikke rapportnumre**: en stigende tæller pr. år, gemt i databasen og i lagerets metadata; et nummer genbruges aldrig – heller ikke hvis et eftersyn fjernes eller en backup gendannes.
- **Demo-knapper er ufarlige**: "Indlæs/Gendan manglende demo-data" tilføjer kun manglende demo; "Slet demo-data" sletter kun demo-poster, kræver at man skriver SLET og tager først en sikkerhedskopi. Egne eftersyn og rapporter røres aldrig.
- **Tomt lager ≠ demodata**: Findes appen tidligere brugt, men data mangler, indlæses ingen demodata. Appen går i beskyttet tilstand og tilbyder gendannelse.
- **Flere faner/vinduer**: versionskontrol i selve skrivningen + besked mellem faner. En fane med forældet data låses og kan ikke overskrive; man kan gemme sin version som fil.

## 4. Rapportarkiv
- Ved afslutning genereres den endelige PDF (alle fotos, underskrifter, Fotobilag) **én gang** og gemmes som selvstændig fil med SHA-256 (verificeret ved læsning tilbage). Kan ikke overskrives.
- "Download PDF", "Send rapport" og "Del" bruger den **gemte original** – rapporten ændrer sig ikke, selvom appen opdateres.
- System → Rapportarkiv: søg på kundenavn, dato, rapportnummer, reolnummer; åbn eller download.
- Rapporter fra før RC5.7 (original-PDF var ikke gemt) arkiveres ved første start med mærket "genereret ved opgradering til RC5.7". Kræver at PDF-biblioteket kan indlæses (som ved normal PDF-oprettelse).

## 5. Backup
- **System → Eksportér samlet backupfil**: én JSON-fil med alle eftersyn, kunder, indstillinger, fotos, underskrifter, de låste originaler og alle arkiverede PDF'er.
- Filen **verificeres, før den markeres gennemført**: kontrolsum, alle PDF'ers SHA-256 og antal (eftersyn, fotos/underskrifter, PDF'er) sammenlignes med den kørende database. Fejler det, vises "Backup mislykkedes" og ingen succes registreres.
- Status (System, og på forsiden når der er et problem): **Seneste verificerede backup: dato** / **Backup mangler** / **Backup mislykkedes** / advarsel efter 7 dage.
- "Verificeret" betyder, at **filens indhold er kontrolleret**. At filen er gemt det rigtige sted, kan appen ikke vide – inspektøren skal flytte den til OneDrive eller anden godkendt placering. På mobil/tablet findes "Del backupfil" (deleark → fx OneDrive).
- **Interne kopier** (System → Interne kopier): automatisk efter hvert afsluttet eftersyn, før migration/gendannelse/sletning og hvert 5. minut under igangværende arbejde (kun hvis der er ændringer). Roterer (3 igangværende, 6 afsluttede, sikkerhedskopier før indgreb bevares). **De ligger i samme browser og beskytter IKKE mod ryddet browserdata eller mistet enhed.**

## 6. Gendannelse
System → Gendan fra backupfil (eller intern kopi). Appen viser først: oprettelsesdato, appversion, kontrolsum, antal kunder/eftersyn/afsluttede/reoler/skader/fotos/PDF'er, datointerval og rapportnumre – sammenholdt med nuværende data, samt advarsel hvis der er gemt ændringer efter backuppens dato.
- **Flet (standard):** tilføjer det der mangler; eksisterende eftersyn, nyere registreringer og arkiverede rapporter overskrives ikke.
- **Erstat:** kræver at man skriver GENDAN; eftersyn der kun findes nu flyttes til papirkurv.
- Begge: **automatisk verificeret sikkerhedskopi først**; efter gendannelse læses data tilbage og kontrolleres, før "gendannet" vises. Arkiverede PDF'er slettes aldrig.
- Ældre RC5.5-backupfiler (JSON) kan gendannes (uden kontrolsum – vises).

## 7. Begrænsninger (ærligt)
- **Ingen automatisk ekstern backup.** Kræver en central løsning (model B i analysen) – ikke indført.
- Kun testet i Chromium (desktop-emulering). **Ikke testet på rigtige iOS/Android-enheder.**
- **iOS/Safari:** Safari kan rydde script-skrevet data efter længere tids inaktivitet for sider, der ikke er lagt på hjemmeskærmen (MDN/WebKit). Læg ReolScan på hjemmeskærmen; `persist()` kan afslås. Appen kan ikke kæde filer til en mappe (File System Access findes ikke i Safari) → backup sker via download/Filer eller deleark. Baggrunds-timere sættes på pause, så periodiske interne kopier kun tages, mens appen er åben. Meget store backupfiler (mange fotos) bygges i hukommelsen og kan fejle på ældre iPhones/iPads – så meldes "Backup mislykkedes" i stedet for succes.
- **Android/Chrome:** Persistent lager bevilges ofte til installeret app, men "Ryd data/lager" i Android eller Chrome sletter ALT inkl. interne kopier → ekstern backupfil er afgørende. Deleark med filer virker normalt.
- Hård lukning (batteri ud/app dræbt) inden for få hundrede millisekunder efter en ændring kan miste netop den ændring; almindelig lukning/skift af app gemmer straks, og lukning med ugemte ændringer advares.
- Fingeraftrykket for lås bruger længde + start/slut af lange tekster (fotos/underskrifter); fuldt indhold sikres i den uforanderlige kopi og i backupfilen.
- Låsen beskytter mod brugerfejl og programfejl i appen – ikke mod en person med adgang til browserens udviklerværktøjer eller til enheden. Data er ikke krypteret; PIN beskytter kun System-menuen.
- Backupfilen er ukrypteret og indeholder kundedata + fotos: opbevar kun på godkendt placering.
- Gendannelse sammenligner pr. eftersyn-id; er samme eftersyn ændret begge steder, bevares det nuværende (ved "Flet").
- Demo-eftersyn, der er afsluttet, arkiveres også som PDF (kan ikke slettes fra arkivet i appen).
