# Ændringslog RC5.6 (fra RC5.5)
Kun datasikkerhed. Uændret: layout, 18 kontrolpunkter, sikkerhedsbrochure, fotos, rapportdesign (PDF-generatoren er uændret), maildeling.
- Lager: localStorage → IndexedDB, verificeret migration, original bevaret. Service-worker-cache `reolscan-rc56-v1` (automatisk opdatering).
- Afsluttede eftersyn låst; revisioner; unikke rapportnumre (tæller); automatisk gendannelse af låst original ved fejlagtig ændring.
- Rapportarkiv (System → Rapportarkiv): PDF gemmes ved afslutning, søg, åbn/download; Download/Send/Del bruger den gemte original.
- Backup: samlet backupfil med verificering; backupstatus (System + advarsel på forsiden); interne kopier med rotation; Del-backupfil på enheder med deleark.
- Gendannelse: oversigt, flet/erstat, sikkerhedskopi først, verificering efter.
- Flere faner: versionskontrol, låsning af forældet fane.
- Demo-knapper gjort ufarlige (tilføjer/sletter kun demo, bekræftelse + sikkerhedskopi). Ingen automatisk demodata, hvis data mangler.
- UI-tilføjelser (ingen eksisterende layout ændret): System-panel "Datasikkerhed og backup"; System-flise "Eksport" (dublet af Backup) er erstattet af "Rapportarkiv"; knappen "Opret revision"; advarselsbånd på forsiden kun når backup mangler/mislykkedes/er gammel.
- Bevidst ændret adfærd: en afsluttet rapport kan ikke længere "regenereres" ud fra ændrede data – den gemte original leveres.
