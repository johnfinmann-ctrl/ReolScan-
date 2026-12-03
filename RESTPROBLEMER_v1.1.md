# Resterende problemer og forbehold — v1.1
1. **Fysiske enheder ikke testet** (iPhone, iPad, Android, Windows-PC med reel hardware, kamera, mikrofon/tale-til-tekst, rigtig Web Share-dialog). Se QA-rapport.
2. **Del PDF** er testet med simuleret `navigator.canShare/share` i Chromium. Om iOS/Android viser den ønskede mailapp med PDF vedhæftet skal bekræftes på enhederne. Knappen skjules på platforme uden Web Share API (fx Windows-desktop); der bruges Download.
3. Skrifttyper (Oswald/Inter) hentes fra Google Fonts, og jsPDF/QR-kode fra cdnjs ved første indlæsning; offline bruges service-worker-cache/systemskrifter (uændret fra tidligere versioner). Ikoner og illustrationer er helt lokale.
4. Illustrationerne er forenklede og vejledende, ikke målfaste tegninger af et bestemt reolfabrikat. Placering af komponenter bør gennemses af Reoler A/S fagligt (**kræver godkendelse**).
5. Reoltypebestemte kontrollister, grænseværdier og anbefalingstekster er uændrede og **skal stadig valideres mod DS/EN 15635 og Reoler A/S' procedurer** (se FAGLIGE_SPOERGSMAAL.md).
6. Små emoji i native dialogbokse (confirm/alert) findes ikke; i `<option>`/placeholder er emoji fjernet.
7. Hård lukning få hundrede ms efter en ændring kan miste netop den ændring (uændret fra RC5.7 Trin A).
8. Ældre test 61 forventer den gamle knapfarve (#00305F) — forventet afvigelse pga. ny palette. Test 56 "Ulæseligt foto" fejler også i RC5.6 (testfixture, ikke funktionsfejl).
9. Trin B–D (arkivpakke/ZIP, afslutningsside + delvist eftersyn, fuld simulation) er udskudt som besluttet.
