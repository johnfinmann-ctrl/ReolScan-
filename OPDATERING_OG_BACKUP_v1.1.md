# Opdatering af GitHub Pages til v1.1 — trin og backup
Gør dette FØR publicering. Intet er publiceret endnu; GitHub-URL og filnavne er uændrede.

## 1. Backup (skal tages af dig — jeg har ikke adgang til jeres enheder eller GitHub)
1. **I appen på hver enhed med rigtige data (iPhone, iPad, PC):** System → Backup → "Hent backupfil". Vent på "Seneste verificerede backup" (appen læser filen tilbage og kontrollerer den). Gem filen i OneDrive. Appens egen status viser først "verificeret", når kontrollen er bestået.
2. **GitHub:** Download nuværende repo som ZIP (Code → Download ZIP) eller tag en kopi/tag i repoet. Sammen med ReolScan_RC5.6.zip og ReolScan_RC5.7_trinA.zip er det jeres rollback.
3. Eksisterende data ligger i browserens IndexedDB og berøres ikke af opdateringen (testet: kunder, rapporter, igangværende eftersyn, PDF-arkiv).

## 2. Opdatering
1. Upload filerne fra ReolScan_v1.1_OPDATERING_aendrede_filer.zip (index.html, sw.js, dokumentation) til samme mappe/repo som nu. Samme filnavne og URL.
2. Vent 1–2 minutter på GitHub Pages. Åbn appen online; ny version hentes automatisk (service worker `reolscan-v11-v1`).
3. Tjek System → Licens og version: "v1.1 – Industrial Design", og at kunder/rapporter findes.

## 3. Rollback
Genindsæt index.html og sw.js fra ReolScan_RC5.6.zip eller ReolScan_RC5.7_trinA.zip. Data i IndexedDB kan læses af begge.
