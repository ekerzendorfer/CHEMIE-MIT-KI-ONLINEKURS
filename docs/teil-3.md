# Teil 3: Vom Messen zum Modellieren

Wie lässt sich aus einer Aminosäuresequenz eine Proteinstruktur vorhersagen? Was zeigt die berechnete Bindungslage eines Wirkstoffs – und welche Fragen bleiben damit offen? Der dritte Teil von **CHEMIE mit KI** führt von kleinen Molekülen zu Proteinen und ihren Wechselwirkungen mit Wirkstoffen. Hier finden Sie die Forschungswege, vorbereiteten Daten und Begleitmaterialien zum Artikel.

[Interaktive Timeline öffnen](https://ekerzendorfer.github.io/STRUKTURMODELL_TIMELINE/){ .md-button .md-button--primary }
[Zum App-Portal](https://ekerzendorfer.github.io/CHEMIE_KI_LINKS/){ .md-button }

## Einstieg über die Timeline

Die [Timeline der Strukturaufklärung](https://ekerzendorfer.github.io/STRUKTURMODELL_TIMELINE/) verbindet die historische Entwicklung mit Quellen, Modellen und den Lernwerkstätten. Für den Einstieg genügt eine ausgewählte Station. Zwei Fragen begleiten die weitere Arbeit:

- **Worauf beruht die dargestellte Struktur?** Auf Messdaten, einer klassischen Rechnung oder einer KI-Vorhersage?
- **Welche Aussage ist damit möglich – und was müsste zusätzlich untersucht werden?**

Die [eigene Timeline-Kursseite](proteinfaltung/timeline.md) enthält die Übersicht aller 14 Stationen, direkte Stationslinks, Bedienhinweise und einen Vorschlag für einen Unterrichtseinstieg von etwa 15–20 Minuten.

## Drei Werkstätten, drei Artikelbeispiele

| Werkstatt | Leitfrage und Beispiel | Im Kurs beginnen |
|---|---|---|
| **MOLEKÜLWERKSTATT** | Warum kann Cyclohexan verschiedene räumliche Formen annehmen? Modelle betrachten, Geometrien vergleichen und berechnete Energien einordnen. | [Werkstatt und drei Werkzeuge](molekuellabore/index.md) · [Forschungsweg Cyclohexan](molekuellabore/cyclohexan.md) |
| **GEN-PROTEINWERKSTATT / GPL** | Was lässt sich über den Austausch einer Aminosäure sagen? TC5b und die Variante W6G von den Codons bis zum Strukturvergleich untersuchen. | [Gemeinsamer Einstieg und vier Forschungswege](proteinfaltung/gen-proteinwerkstatt.md) · [TC5b/W6G Schritt für Schritt](proteinfaltung/tc5b-w6g.md) |
| **COX-LABOR** | Wie bindet Ibuprofen an COX-2? Experimentelle Struktur und Vorhersagen von Boltz-2 und AlphaFold 3 chemisch prüfen. | [COX-LABOR mit Lehrkräfteband](proteinfaltung/cox-labor.md) · [Direkt zum KI-Vergleich im Kurs](proteinfaltung/cox-labor.md#ki-vergleich) |

Die Wege lassen sich einzeln einsetzen. Wer alle drei bearbeitet, übt zunächst das Lesen kleiner Molekülstrukturen, untersucht anschließend ein Proteinbeispiel und beurteilt schließlich einen Protein-Wirkstoff-Komplex.

## Ein möglicher Arbeitsablauf

1. **Eine Vermutung festhalten.** Vor dem Öffnen des Vergleichs eine begründete Erwartung zur jeweiligen Frage formulieren.
2. **Gezielt untersuchen.** Eine passende Ansicht wählen, relevante Stellen vergleichen und bei Bedarf Abstände oder Modellwerte ablesen. Die verwendete Datenquelle notieren.
3. **Chemisch deuten.** Beobachtung und Erklärung trennen: Welche Eigenschaften der Struktur stützen die Vermutung? Welche sprechen dagegen?
4. **Eine begrenzte Aussage sichern.** Im eigenen Protokoll festhalten, was sich aus den Ergebnissen ableiten lässt und welche zusätzliche Untersuchung nötig wäre.

Für **TC5b/W6G und COX/Ibuprofen liegen berechnete Modelle bereits vor**. Eigene KI-Rechnungen sind eine freiwillige Vertiefung. Die Arbeit an den Artikelbeispielen kann deshalb mit dem Vergleich und der Auswertung beginnen.

## Was die Werkzeuge berechnen – und was die Daten belegen

| Art des Ergebnisses | Beispiel im Kurs | Aussagegrenze |
|---|---|---|
| **Regelbasierte Verarbeitung** | Codons übersetzen, Strukturformeln lesen, Abstände aus vorhandenen Koordinaten bestimmen | Eine korrekte Verarbeitung erklärt noch nicht, ob die zugrunde liegende Struktur zutrifft. |
| **Klassische Modellrechnung** | Konformationssuche und Geometrieoptimierung mit einem Kraftfeld | Die Ergebnisse hängen vom Modell und den gewählten Bedingungen ab. Relative Potentialenergien sind keine experimentellen freien Energien. |
| **KI-Vorhersage** | Proteinstruktur oder gemeinsame Struktur eines Proteins und eines Liganden vorhersagen | Modellkonfidenz ist kein experimenteller Nachweis. Die Vorhersage zeigt auch keinen zeitlichen Faltungs- oder Bindungsverlauf. |
| **Experimentelle Evidenz** | NMR- oder Röntgenstrukturen als Referenz; Messdaten zur Hemmung eines Enzyms | Eine aus Messdaten bestimmte Struktur und eine gemessene biologische Wirkung beantworten unterschiedliche Fragen. |

Die Quellen und die Grenzen der jeweiligen Vergleiche sind in den drei Forschungswegen angegeben. Gerade Abweichungen zwischen Modell und Referenz liefern sinnvolle Anlässe, Eingaben, Stereochemie und chemische Annahmen genauer zu prüfen.

## Material für den Unterricht

- **Kleine Moleküle:** [Neun Forschungsfälle und zusätzliche Aufgaben](molekuellabore/lernpfade.md). Die Werkstatt führt das eigene Forschungsprotokoll; die Werkzeugseiten erläutern Ansicht, Rechnung und Datenherkunft.
- **Proteine:** [TC5b/W6G mit Arbeitsaufträgen, Auswertung und Quellen](proteinfaltung/tc5b-w6g.md). Weitere Kursanleitungen führen zu [Acetazolamid und Zink](proteinfaltung/acetazolamid.md), zur [Mutation H94N](proteinfaltung/h94n.md) und zum [Fluoreszenzwechsel von Grün zu Blau](proteinfaltung/fluoreszenz.md).
- **Wirkstoffdocking:** [Lehrkräfteband im Kurs](proteinfaltung/cox-labor.md), [Schülerskriptum](https://ekerzendorfer.github.io/COX_LAB/docs/unterricht/COX_LAB_Forschungsskriptum_SEK2_V1.2.html) und [Materialsammlung mit Downloads](https://ekerzendorfer.github.io/COX_LAB/materialien.html).

## Ergänzung zum Artikel: Digitales Analytiklabor

Im Digitalen Analytiklabor untersuchen SchülerInnen eine virtuelle Probe über verknüpfte Analysewege. Sie planen Trenn- und Messschritte, werten simulierte Messdaten aus und führen ihre Befunde im Laborjournal zusammen.

[Zur Anleitung und zum Beispiel im Kurs](analytik/digitales-analytiklabor.md){ .md-button }
[Digitales Analytiklabor öffnen](https://ekerzendorfer.github.io/CHEMIE_ANALYTIK_HUB/){ .md-button }
