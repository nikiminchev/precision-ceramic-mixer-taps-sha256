# Keramische Mischarmaturen mit Feinregelung

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Version 0.1.1 · 20. Dezember 2026 · Offener Forschungsvorschlag (nicht experimentell validiert)**

## 1. Ziel

Untersucht werden Werkstoffe und Oberflächenbehandlungen für gleitende Dicht- und Steuerscheiben keramischer Kartuschen in Einhebelmischern, um Wasserdurchfluss und Temperatur feiner, gleichmäßiger und reproduzierbarer einzustellen. Im Mittelpunkt steht poliertes Zirkonoxid (ZrO₂) mit einer diamantähnlichen Kohlenstoffbeschichtung (DLC) im Vergleich mit geeigneten Alternativen.

Feinregelung bedeutet, dass eine kleine beabsichtigte Hebelbewegung eine kleine, vorhersagbare und reproduzierbare Änderung der Wasserabgabe bewirkt, ohne Haften, Ruckeln oder unbeabsichtigtes Verstellen. Eine geringe Betätigungskraft allein reicht nicht aus.

## 2. Wissensstand und Forschungshypothesen

Ziegler et al. (2023) [1](REFERENCES.md#ref-1) untersuchten für Mischkartuschen repräsentative Aluminiumoxid-Kontakte bei unterschiedlichen Temperaturen und mit verschiedenen Schmierstoffen. Laut veröffentlichter Zusammenfassung besteht ein Zielkonflikt zwischen Reibung und Verschleiß: Leichtere Bewegung bedeutet nicht automatisch längere Lebensdauer. Oerlikon Balzers (2022) [2](REFERENCES.md#ref-2) stellte ta-C für keramische Dichtscheiben von Armaturen vor; eine undatierte Herstellerbroschüre (Dokument HQ129EN, Code 1905) beschreibt die kommerzielle ta-C-Beschichtung BALINIT® MILUBIA für Mischarmatur- und Thermostatscheiben und berichtet geringere Betätigungskräfte, Verschleiß und Kalkablagerungen [5](REFERENCES.md#ref-5). Dies sind Herstellerangaben, keine unabhängige Bestätigung.

Das Projekt beansprucht somit weder die Erfindung gleitender keramischer Mischscheiben noch deren DLC-Beschichtung. Der vorgeschlagene Beitrag ist ein vergleichendes Forschungsprogramm zur reproduzierbaren Feinregelung und zur spezifischen Hypothese DLC-beschichteten Zirkonoxids gegenüber geeigneten Alternativen. Überlegenheit, Neuheit, patentrechtliche Handlungsfreiheit, Sicherheitszertifizierung und gemessene Leistung werden nicht beansprucht; die Quellen belegen nicht die Wirksamkeit dieser Kombination.

| Kandidat | Forschungsansatz und offene Fragen |
|---|---|
| A — Poliertes Aluminiumoxid (Al₂O₃), unbeschichtet | Referenz: Reibung, Verschleiß und Leckage mit geeignetem Schmierstoff bestimmen. [1](REFERENCES.md#ref-1) |
| B — Poliertes Zirkonoxid (ZrO₂), unbeschichtet | Möglicher Zähigkeitsvorteil; Alterung in Wasser, Oberflächenqualität, Reibung, Verschleiß und Kosten der gewählten Sorte prüfen. [6](REFERENCES.md#ref-6) [11](REFERENCES.md#ref-11) |
| C — Siliziumkarbid (SiC), unbeschichtet | Kandidat für Verschleißfestigkeit; tatsächliche Reibung, Herstellbarkeit, Dichtwirkung und Kosten prüfen. [7](REFERENCES.md#ref-7) |
| D — Aluminiumoxid + DLC | Beschichtungseffekt vom Substratwechsel trennen. [2](REFERENCES.md#ref-2) [5](REFERENCES.md#ref-5) |
| E — Zirkonoxid + DLC | Haupthypothese: Eine geeignete Beschichtung könnte Stick-Slip bei erhaltener Dichtheit verringern; Haftung, Verschleißpartikel, Eigenspannungen und Alterung untersuchen. |

DLC ist eine Werkstofffamilie. [8](REFERENCES.md#ref-8) Zusammensetzung (z. B. ta-C), Dicke, Abscheideverfahren, Zwischenschicht, Gegenlauffläche, Substratsorte, Rauheit, Ebenheit und Eigenspannungen dokumentieren. Definierte beschichtete/unbeschichtete Scheibenpaarungen untersuchen und nicht auf alle Paarungen verallgemeinern. Trinkwasserverträgliche Schmierstrategien unter gleichen Bedingungen vergleichen.

**H1:** Eine qualifizierte DLC-beschichtete Zirkonoxidpaarung könnte Losbrechreibung und den Unterschied zwischen Anfahr- und Bewegungswiderstand verringern, sodass kleinere reproduzierbare Hebelbewegungen als bei A möglich sind.

**H2:** Angepasste Durchlassgeometrien und Hebelübersetzungen könnten die hydraulische Auflösung unabhängig vom Werkstoff verbessern.

**H3:** Verbesserungen müssen auch nach repräsentativem Verschleiß, Einwirkung der Wasserchemie und Stillstand erhalten bleiben, ohne Dichtheit, Einstellstabilität oder Gesundheitsschutz zu beeinträchtigen. Widerlegte Hypothesen sind gültige Ergebnisse.

## 3. Werkstoffe und hydraulische Auflösung

Werkstoffpaarung, Schmierstoff, Ebenheit, Vorspannung und Führungen bestimmen Betätigungskraft und Bewegungsstetigkeit. Geometrie der Warm- und Kaltwasseröffnungen, Hebelkinematik, Spiel und Versorgungsbedingungen bestimmen die Änderung von Durchfluss und Mischung.

Technische Vorveröffentlichung: Die veröffentlichte britische Patentanmeldung GB2108634A (Daniel Meylan, 1983) [9](REFERENCES.md#ref-9) beschreibt Keramikscheiben mit zusammenwirkenden Öffnungen sowie relativer Dreh- und Translationsbewegung zur Einstellung von Durchfluss und Mischung. Dies ist eine technische Offenbarung, keine Bewertung von Patentrechten oder Leistungsnachweis.

Hebelkoordinaten x (Öffnung) und y (Mischung), Warm- und Kaltwasserzuflüsse Qh und Qc sowie Auslauftemperatur T erfassen. Gesamtdurchfluss Q = Qh + Qc. Bei idealer stationärer Mischung mit vergleichbaren Wassereigenschaften und vernachlässigbaren Wärmeverlusten gilt T ≈ (Qh·Th + Qc·Tc)/(Qh + Qc), für Q > 0. Die tatsächliche Auslauftemperatur messen. Diese vereinfachte Beziehung folgt aus Massen- und Energieerhaltung im stationären Zustand; sie ist weder ein Messergebnis noch ein Kartuschenmodell Dritter.

Q(x,y) und T(x,y) bei kontrollierten Zulaufdrücken und -temperaturen kartieren. Kleine Schritte in beiden Richtungen, lokale Empfindlichkeit, Kopplung der Stellgrößen, Hysterese und unbeabsichtigte Bewegung untersuchen. Öffnungen und Mechanik so gestalten, dass kleine Durchflüsse und der angestrebte Temperaturbereich gut regelbar bleiben, ohne nutzbaren Maximaldurchfluss oder zuverlässige Absperrung zu beeinträchtigen.

## 4. Vorgeschlagenes Versuchsprotokoll

1. **Vorab festlegen:** Keramiksorten, Kontaktpaarungen, Schmierstoff, Geometrie, Vorspannung, Druck-/Temperaturbereiche, Wasserhärte und -chemie, Toleranzen, Stillstandszeiten, Lebensdauerzyklen und Akzeptanzgrenzen. Stichprobengröße anhand von Vorversuchen bestimmen; mehrere unabhängig hergestellte Proben und zufällige Testreihenfolge verwenden. Messunsicherheit dokumentieren.
2. **Vorauswahl:** Bei repräsentativen Kontaktdrücken und Gleitgeschwindigkeiten Losbrech- und Bewegungsreibung, Stick-Slip, Verschleiß, Oberflächenänderungen, Schichthaftung und Partikel unter typischen feuchten und geschmierten Bedingungen erfassen. Probenversuche dienen nur der Vorauswahl.
3. **Werkstoffeffekte isolieren:** A–E in geometrisch übereinstimmenden Kartuschen mit kontrollierter Montage und Schmierung vergleichen. Unvermeidbare Unterschiede bei Ebenheit, Rauheit und Vorspannung erfassen.
4. **Geometrie getrennt optimieren:** Öffnungsformen und Übersetzungsverhältnisse mit qualifizierten Werkstoffpaarungen vergleichen; Originalgeometrie als Kontrolle verwenden.
5. **Vollständige Kartuschen prüfen:** Auf einem isolierten, instrumentierten Wasserprüfstand Öffnen/Schließen sowie Warm-/Kalt-Verstellungen wiederholen, einschließlich kleiner Schritte, Richtungswechsel, niedriger Durchflüsse, unterschiedlicher Zulaufbedingungen, langer Stillstände und Verschleißzyklen. Nach Alterung mit repräsentativer Wasserhärte und Reinigungs-/Chemikalieneinwirkung erneut prüfen.
6. **Messen und berichten:** Maximales Losbrechmoment und stationäres Bewegungsmoment am Hebel (N·m), deren Differenz, sichtbare Sprungweite und Spiel (Grad oder mm), kleinste zuverlässig unterscheidbare Änderungen von Q (L/min) und T (°C), Hysterese, Drift, Leckage (mL/min), Verschleiß, Partikel, Schichtintegrität, Druck-/Temperaturbedingungen und Messunsicherheit. Beide Bewegungsrichtungen und Wiederholungen erfassen.
7. **Bewerten:** Schätzwerte und Unsicherheit mit Referenz und vorher festgelegten Grenzen vergleichen. Kandidaten nur weiterverfolgen, wenn sich die nutzbare Auflösung verbessert und Betrieb sicher, stabil, dicht und ausreichend langlebig bleibt. Herstellungskosten und Wartbarkeit berücksichtigen; nicht allein nach Reibung bewerten.

## 5. Sicherheit und Grenzen

Dieser Vorschlag ist weder ein zertifiziertes Produkt noch eine Fertigungszeichnung oder Reparaturanleitung. Experimentelle Teile nicht in Haushalts- oder Trinkwasseranlagen einbauen. Einen isolierten, geeigneten Laborprüfstand verwenden; Gefahren durch heißes Wasser, Druck, Leckage und Verbrühung beherrschen. Die gesamte wasserberührte Baugruppe einschließlich Beschichtungen, Zwischenschichten, Schmierstoffen, Dichtungen und freigesetzten Verschleißpartikeln bewerten.

Die Anforderungen des Zielmarktes für Trinkwasser und Produktkonformität sind zu prüfen. Ausgangspunkte sind Artikel 11 der Richtlinie (EU) 2020/2184 [3](REFERENCES.md#ref-3) und NSF/ANSI/CAN 61 [4](REFERENCES.md#ref-4). Aus einer allgemeinen Werkstoffbezeichnung lässt sich keine Konformität ableiten. Migration, relevante Gesundheitswirkungen, gegebenenfalls mikrobielles Wachstum, Schichtintegrität und mechanische Sicherheit prüfen und erforderliche Bewertungen/Zertifizierungen vor bestimmungsgemäßer Nutzung einholen.

Für mechanische Eigenschaften ist EN 817:2024/AC:2025 (siehe Geltungsbereich der BS EN 817:2024) [10](REFERENCES.md#ref-10) ein relevanter Ausgangspunkt für anwendbare Typprüfungen, unter anderem Hydraulik, Dichtheit, Druckfestigkeit und Dauerhaltbarkeit. Die endgültigen wasserberührten Werkstoffe sind nicht erfasst; Konformität wurde nicht geprüft.

## 6. Offene Forschung und Reproduzierbarkeit

Methoden, Kalibrierung, Rohbeobachtungen, Auswertungen, Unsicherheiten, Ausfälle, negative Ergebnisse, Protokolländerungen und unabhängige Replikationen veröffentlichen. Beobachtungen, Hypothesen und validierte Schlussfolgerungen trennen. Werkstoffwissenschaft, Tribologie, Sanitärtechnik, Hersteller und Fachleute für Barrierefreiheit zur Prüfung oder Wiederholung einladen. Revisionen in Git erhalten. Interessenkonflikte und Grenzen offenlegen; weder Wissen noch ungünstige Ergebnisse verbergen.

Diese Erstversion enthält keine Versuchsdaten. Die gemeinsamen [Quellen](REFERENCES.md) sind Literatur- und Sicherheitsgrundlagen, keine Bestätigung der Haupthypothese.

Zitiergrundsatz: Bei jeder zuordenbaren Aussage die ursprüngliche Studie, den Erfinder, Hersteller oder Herausgeber nennen und begutachtete Forschung, Patentoffenbarung, Herstellerangaben und Regelwerke unterscheiden. Mehrfachpublikationen desselben Anbieters sind keine unabhängigen Belege. Tatsächlich eingesehene Quellen und Grenzen angeben; fremde Tabellen und Abbildungen nicht ohne Erlaubnis übernehmen. Vorarbeiten auch bei neuen Hypothesen oder Prüfmethoden anerkennen.

## 7. Lizenz

Die ursprüngliche Dokumentation steht unter [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Namensnennung: „Precision ceramic mixer taps project contributors“, mit Quellrepository und Version, sofern vorhanden. Weitergabe und Bearbeitung, auch kommerziell, sind gemäß den Lizenzbedingungen erlaubt. Drittquellen behalten ihre jeweiligen Rechte. CC BY 4.0 gewährt keine Patent- oder Markenrechte; diese Version enthält keine Hardware-Konstruktionsdateien oder Software. Siehe den [Lizenztext](https://creativecommons.org/licenses/by/4.0/legalcode.de).
