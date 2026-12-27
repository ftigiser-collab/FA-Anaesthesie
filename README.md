# Prüfungsfragen — Facharzt Anästhesiologie / DESA

354 mündliche Prüfungsfragen im Stil der deutschen Facharztprüfung und der EDAIC Part II
(European Diploma in Anaesthesiology and Intensive Care). Jede Frage beginnt mit einer
klinischen Situation.

## Aufbau jeder Karte
1. **Frage** — klinischer Einstieg, so wie ein Prüfer sie stellt
2. **Antwort** — strukturiert zum lauten Vortragen
3. **Einfach erklärt** — bei physikalischen, physiologischen oder statistischen Grundlagen (103 Fragen)
4. **Prüfer hakt nach** — zwei typische Folgefragen mit Kurzantwort
5. **Aktuelle Studien** — eigene Kategorie, nur wo relevante Evidenz existiert (106 Fragen)
6. **Abkürzungen** — jede im Text vorkommende Abkürzung wird automatisch aufgelöst
7. **Nachlesen** — Themengebiet zum gezielten Vertiefen

## Domänen
**Grundlagen (Paper A)**
A Messtechnik, Gerät & Sicherheit (33)
B Angewandte Physiologie (44)
C Angewandte Pharmakologie (46)
D Angewandte Anatomie & Regionalverfahren (29)
E Evidenz am Krankenbett (29)

**Klinik (Paper B)**
F Narkose bei Vorerkrankungen (32)
G Regionalanästhesie (27)
H Kinderanästhesie (24)
I Spezielle Eingriffe (16)
J Intensivmedizin (32)
K Notfallmedizin & Reanimation (13)
L Schmerztherapie (8)
M Prämedikation, Aufklärung & Recht (21)

## Wie man damit arbeitet
Antwort laut und frei vortragen, bevor man sie aufdeckt. In der EDAIC zählt die Antwortstruktur
ausdrücklich mit — bewährt hat sich präoperativ, intraoperativ, postoperativ; beim Zwischenfall
Sofortmaßnahmen, Diagnostik, Therapie, Nachsorge.

## Funktionen
- Helles und dunkles Design, umschaltbar über das Sonnen- bzw. Mondsymbol oben rechts;
  die Wahl wird gespeichert
- Trefferquote je Bereich: Anteil sitzt / unsicher / nicht gewusst über alle Antworten,
  dazu Zahl der bearbeiteten Fragen und der Lernstand nach Leitner-Box
- Fortschritt sichern: Export als JSON-Datei und Wiedereinlesen, etwa für den Gerätewechsel
  oder nach dem Leeren des Browserspeichers
- Leitner-System mit 5 Boxen, Intervalle 1 / 3 / 7 / 16 / 35 Tage
- Eigene Ansicht "Aktuelle Studien" über alle Fragen mit Studienbezug
- Filter "Korrigiert 12/2026" in der Referenz: alle Karten, deren Inhalt im Dezember 2026 berichtigt wurde
  (Liste mit Gründen in `KORREKTUREN.md`)
- Referenzmodus mit Volltextsuche über Frage, Antwort, Nachfragen, Erklärung, Studien und Querverweis
- Fortschritt je Domäne, nur lokal auf dem Gerät gespeichert

## Installieren
Als Repo auf GitHub Pages (siehe unten) oder direkt aus der Einzeldatei: Findet die Datei die
übrigen Repo-Dateien nicht, reicht sie sich selbst ein eingebettetes Manifest mit echten Icons
nach. Über https ausgeliefert lässt sich damit auch die Einzeldatei über das Browsermenü
als App installieren.

## Auf GitHub Pages veröffentlichen
1. Repo anlegen, alle Dateien inklusive Ordner `icons/` hochladen
2. Settings → Pages → Branch `main`, Ordner `/ (root)`
3. Heißt das Repo nicht `pruefungsfragen`, das Feld `"id"` in `manifest.webmanifest` anpassen
4. Android/Chrome: Menü → App installieren. iOS/Safari: Teilen → Zum Home-Bildschirm

Bei Inhaltsänderungen `VERSION` in `sw.js` hochzählen, sonst liefert der Cache die alte Fassung.

## Quellen aus A&I
Eingearbeitet ist die S3-Leitlinie „Perioperative Versorgung von Patient:innen mit Frailty"
(Anästh Intensivmed 2026;67:LL1–LL63, AWMF 001-048) mit Empfehlungsgraden und Evidenzqualität
(Karten F19–F24, E26), die S1-Leitlinie „Hygieneempfehlungen für die Regionalanästhesie"
(Anästh Intensivmed 2026;67:30–33, AWMF 001-014; Karten G25–G26) und die Übersicht zum
perioperativen Management der Herzinsuffizienz mit SGLT2-Inhibitoren (Anästh Intensivmed
2026;67:4–15; Karten F25–F27) sowie die CME „Anästhesie bei chronischer Niereninsuffizienz"
(Anästh Intensivmed 2026;67:77–90; Karten F28, F29, J13) sowie die aktualisierte S3-Leitlinie „Diagnostik und Therapie der
Präoperativen Anämie" (AWMF 001-024, Version 2.0 vom 28.02.2026; Karten F30–F32) und der Open-Access-Übersicht „Update der
Point-of-care-basierten Gerinnungstherapie" (Die Anaesthesiologie 2024;73:110–123; Karten J14–J16) und der CME „Leberversagen — Ursachen, Diagnostik und Therapiekonzepte"
(Anästh Intensivmed 2025;66:461–471; Karten J17–J19) sowie der CME „Gastrointestinale Insuffizienz und Ernährungskonzepte bei
kritisch Kranken" (Anästh Intensivmed 2025;66:329–339; Karten J20–J22) und der CME „Blutungsmanagement unter Therapie mit direkten oralen
Antikoagulanzien" (Anästh Intensivmed 2025;66:413–420; Karten J23–J25) sowie der Open-Access-Übersicht „Vasoaktive Substanzen im septischen Schock —
individualisierte Strategien" (Med Klin Intensivmed Notfmed 2025;120:369–378; Karten J26–J28) und der CME „Künstliche Intelligenz und Apps in der Anästhesiologie"
(Anästh Intensivmed 2025;66:284–291; Karten E27–E29) und der CME „Intensivmedizinische Versorgung schwerverletzter Patientinnen und
Patienten" (Anästh Intensivmed 2025;66:71–82; Karten J29–J31).

Medikamente sind auf den deutschen Markt bezogen: Substanzen ohne deutsche Verfügbarkeit
(Fosphenytoin, Phentolamin, Nicardipin, Isoprenalin, Pancuronium) sind als solche gekennzeichnet
und durch die hierzulande gebräuchlichen Alternativen ersetzt. Der Atemwegsalgorithmus in D12 wurde auf die S1-Leitlinie Atemwegsmanagement
der DGAI von 2023 korrigiert: zwei Versuche je Methode.

## Qualitätsdurchgang (09.09.2026)
Alle Dosierungs-, Karenz- und Grenzwertangaben wurden maschinell extrahiert und die
risikoreichsten gegen die Primärquellen geprüft. Korrigiert bzw. ergänzt wurden dabei:

- **Karenzzeiten vor rückenmarknahen Verfahren**: Die dedizierte Karte war beim Umbau
  verloren gegangen; sie ist als G27 mit der vollständigen Tabelle der S1-Leitlinie
  (AWMF 001-005) neu angelegt. Die verbliebenen Kurzangaben in C17 und G17 waren zu grob
  und sind korrigiert. Neu aufgenommen: nach der Punktion 48–72 h ohne therapeutische
  Antikoagulation mit einem DOAK.
- **Atemwegsalgorithmus**: zwei Versuche je Methode statt drei (S1-Leitlinie DGAI 2023).
- **Körperliche Belastbarkeit**: Selbsteinschätzung „zwei Treppenetagen" statt MET-Quantifizierung
  (DGAI/DGCH/DGIM 2024).
- **Elektive Eingriffe nach Schlaganfall**: frühestens 9 Monate statt 3–6.
- **Lipidrescue bei LAST**: gewichtsabhängiges Regime der ASRA ergänzt, Höchstdosis 12 ml/kg
  in den ersten 30 Minuten.
- **Kinderreanimation**: Adrenalin maximal 1 mg je Bolus ergänzt; ERC-Verweise auf die
  Fassung 2025 (Oktober 2025) aktualisiert.
- **Medikamente auf den deutschen Markt bezogen**: Fosphenytoin, Phentolamin, Nicardipin,
  Isoprenalin und Pancuronium sind als hier nicht verfügbar gekennzeichnet und ersetzt.
- **Widersprüche zwischen Karten harmonisiert**: Desmopressin 0,3–0,4 µg/kg, Idarucizumab
  einheitlich als 2 × 2,5 g, Prothrombinkomplexkonzentrat mit Angabe des jeweiligen Kontexts.

## Hinweis zu den Studien
Studienangaben mit Stand September 2026. Vor der Prüfung stichprobenartig gegen die Primärquelle
prüfen — besonders bei den Arbeiten aus 2025 und 2026. Dosierungen, Grenzwerte und Karenzzeiten
vor klinischer Anwendung gegen Fachinformation und geltende Leitlinie prüfen.
