# GEN-PROTEINWERKSTATT – Code, Struktur und Funktion

Ein Basenaustausch lässt sich in einer Sequenz leicht markieren. Welche Folgen er für ein Protein hat, ist eine andere Frage. In der GEN-PROTEINWERKSTATT untersuchen SchülerInnen, was aus dem genetischen Code folgt, was Strukturmodelle vorhersagen und was experimentell untersucht wurde.

Der gemeinsame Einstieg trägt in der App den Namen **GEN-PROTEINLABOR · GPL**. Von dort führen vier Forschungswege in die passenden Werkzeuge.

[GPL öffnen](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html){ .md-button .md-button--primary }

## Vier Forschungswege zur Auswahl

Wähle die Kursanleitung für die Aufgaben und die aufklappbare Auswertung oder starte direkt in der App. Alle vier Wege lassen sich ohne eigenen KI-Rechenlauf bearbeiten.

| Forschungsfrage | Kursanleitung | App |
|---|---|---|
| **1 · Vom Codon zur Peptidkette** – Artikelbeispiel | [TC5b/W6G](tc5b-w6g.md) | [Weg 1 starten](https://ekerzendorfer.github.io/GENLAB/versions/v0.2a.7-d1/index.html?example=tc5b#tc5bGuide) |
| **2 · Wie bindet ein Hemmstoff?** | [Acetazolamid und Zink](acetazolamid.md) | [Weg 2 starten](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html#weg-2) |
| **3 · Was verändert eine Mutation?** | [Carboanhydrase II und H94N](h94n.md) | [Weg 3 starten](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html#weg-3) |
| **4 · Wie wird aus Grün Blau?** | [CRISPR und Fluoreszenz](fluoreszenz.md) | [Weg 4 starten](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/fluoreszenz/index.html) |

## Welches Werkzeug übernimmt welche Aufgabe?

| Zugang | Aufgabe | Was dabei zu beachten ist |
|---|---|---|
| **GPL** | Eine Frage auswählen und dem zugehörigen Forschungsweg folgen | Der Einstieg verbindet die Werkzeuge und die vorbereiteten Materialien. |
| **GENLAB** | Codons und Aminosäurefolge untersuchen, kurze Peptide chemisch darstellen, Sequenzen verändern und Strukturmodelle vergleichen | Die Übersetzung folgt dem genetischen Standardcode. Eine eingegebene Sequenz wird im Browser nicht automatisch durch KI gefaltet. |
| **PROTEINLABOR** | Experimentelle Protein-Ligand-Strukturen und das Mutationsbeispiel H94N untersuchen | Dargestellte Bindungskontakte und Rückgratähnlichkeit müssen von Messungen zur Aktivität oder Bindungsstärke unterschieden werden. |

Die vorbereiteten KI-Modelle und ihre Auswertung stehen für den TC5b-Weg bereits bereit. Eigene Strukturvorhersagen entstehen in einem externen ColabFold-Lauf und werden anschließend in GENLAB geöffnet. Die freie Sequenzarbeit ist eine freiwillige Vertiefung.

## Welche Frage passt zu meiner Klasse?

### 1. Vom Codon zur Peptidkette: TC5b/W6G

**Leitfrage:** Was kann ein einzelner Basenaustausch bewirken – und welche Aussage lässt sich tatsächlich belegen?

TC5b, auch Trp-cage genannt, ist ein gezielt entworfenes Miniprotein mit 20 Aminosäuren. Seine Größe erlaubt es, Basenfolge, Aminosäurefolge und räumliche Struktur überschaubar miteinander zu verbinden. Für die Ausgangsform stehen eine experimentelle NMR-Referenz und ein KI-Modell bereit; für die Variante W6G wird ein zweites KI-Modell untersucht.[1]

Die fünf Stationen führen vom Übersetzen über den Vergleich mit dem Experiment zur eigenen Vermutung, zum Modellvergleich und zur Begründung. **Für diesen Weg ist kein eigener ColabFold-Lauf erforderlich.**

[Zur Kursanleitung TC5b/W6G](tc5b-w6g.md) · [Forschungsweg direkt starten](https://ekerzendorfer.github.io/GENLAB/versions/v0.2a.7-d1/index.html?example=tc5b#tc5bGuide)

### 2. Wie bindet ein Hemmstoff? Carboanhydrase und Acetazolamid

**Leitfrage:** Welche chemischen Gruppen des Wirkstoffs und seiner Umgebung sind für die Bindung interessant?

Im PROTEINLABOR wird der experimentell bestimmte Komplex der menschlichen Carboanhydrase II mit Acetazolamid untersucht: **PDB 3HS4**. Die Lernenden orientieren sich im Protein, betrachten die Bindungstasche und beziehen das Zinkion in ihre Deutung ein. Eine beobachtete räumliche Nachbarschaft ist dabei zunächst ein Strukturbefund. Eine Aussage über die Stärke der Hemmung benötigt zusätzlich passende Messdaten.[2]

Als Vorbereitung bietet sich der Wirkstoffweg **MW-027** in der [Molekülwerkstatt](../molekuellabore/lernpfade.md) an. Dort lässt sich Acetazolamid zunächst als einzelnes Molekül betrachten.

[Zur Kursanleitung](acetazolamid.md) · [Forschungsweg 2 im GPL öffnen](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html#weg-2)

### 3. Was verändert eine Mutation? H94N

**Leitfrage:** Reicht ein ähnliches Proteinrückgrat für die Aussage „gleiche Funktion“?

Hier werden die experimentellen Strukturen **3HS4 und 2H4N** verglichen. An Position 94 steht in der Variante Asparagin anstelle von Histidin. Die Untersuchung beginnt in der lokalen Umgebung des Zinkions und erweitert sich dann auf das gesamte Rückgrat. So lässt sich prüfen, ob eine geringe globale Strukturabweichung lokale chemische Unterschiede verdecken kann.[2, 3]

Die beiden Strukturen stammen aus Experimenten. Sie werden nicht durch das Eingeben einer Mutation im Browser erzeugt. Auch lassen sich Unterschiede zwischen zwei experimentellen Strukturen nicht ohne Prüfung der Versuchsbedingungen ausschließlich der Mutation zuschreiben.

[Zur Kursanleitung](h94n.md) · [Forschungsweg 3 im GPL öffnen](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html#weg-3)

### 4. Wie wird aus Grün Blau? Fluoreszenz und CRISPR

**Leitfrage:** Wie kann eine Änderung der Basenfolge mit einem sichtbaren Fluoreszenzsignal zusammenhängen?

Der vierte Forschungsweg verbindet eine editierte DNA-Sequenz mit der Aminosäureänderung und dem Fluoreszenzbeispiel. Entscheidend ist auch hier die Zuordnung der Aussage: Die Übersetzung folgt dem Code; ein Strukturmodell kann die räumliche Umgebung veranschaulichen; die beobachtete Fluoreszenz verlangt einen experimentellen Nachweis. Die Darstellung eines CRISPR-Eingriffs in der Lernumgebung ist noch kein durchgeführtes Geneditierungsexperiment.[4] In der Kursanleitung vergleichen die Lernenden die Modellzelle mit den Messpunkten aus Abb. 3B–C der Originalarbeit.[5]

[Zur Kursanleitung](fluoreszenz.md) · [Forschungsweg 4 im GPL öffnen](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/index.html#weg-4)

## Ein Forschungsprotokoll führen

Zu jedem Weg gehören eigene Notizen. Eine hilfreiche Gliederung ist:

1. **Vermutung:** Welche Änderung oder Wechselwirkung erwarte ich, und warum?
2. **Beobachtung:** Welche Sequenzen, Strukturen oder Messdaten habe ich tatsächlich verglichen?
3. **Deutung:** Welche chemischen Eigenschaften helfen, den Befund zu erklären?
4. **Aussagegrenze:** Welche Schlussfolgerung ist noch nicht belegt? Welche Messung könnte sie prüfen?

Bei einer Strukturabbildung sollten die Datenquelle, die dargestellte Kette und gegebenenfalls die Modellnummer mitgesichert werden. Ein Screenshot allein hält diese Informationen nicht zuverlässig fest.

## Freiwillige Vertiefung: eine eigene Sequenz untersuchen

[Freien Durchlauf in GENLAB öffnen](https://ekerzendorfer.github.io/GENLAB/versions/v0.2a.7-d1/index.html?mode=workflow){ .md-button }

Der freie Durchlauf führt von einer eigenen DNA-, mRNA- oder Proteinsequenz zu einem extern berechneten Modell. Anschließend kann eine passende experimentelle Struktur ergänzt oder eine Variante berechnet und verglichen werden.

1. Ausgangsfolge **A** eingeben oder als FASTA übernehmen. Bei einer Nukleotidfolge Eingabetyp, Leserahmen und Übersetzung prüfen.
2. Die Proteinsequenz in das aus dem GPL verlinkte **Fold-Notebook** übernehmen. Ein Klick auf den Notebook-Link überträgt die Sequenz nicht automatisch.
3. Den externen Lauf durchführen und die Ergebnisdatei im Format **`.gpl.json`** wieder in GENLAB öffnen. Die Zuordnung zur tatsächlich berechneten Sequenz prüfen.
4. Bei Bedarf eine experimentelle PDB-Kette ergänzen. Gleiche Namen genügen nicht: Sequenz, betrachteter Abschnitt und Kette müssen zum Vergleich passen.
5. Für die Variante **B** eine Änderung begründen, erneut berechnen und anschließend die beiden Modelle vergleichen. Die Sequenzänderung allein erzeugt noch keine neue Struktur.

Der eigene Colab-Lauf setzt eine nutzbare Colab-Sitzung und verfügbare Rechenressourcen voraus. Für die vorbereiteten Forschungswege ist das nicht erforderlich. **„Pause & Fortsetzen“** ermöglicht es im freien GENLAB, einen Arbeitsstand für die Weiterarbeit zu sichern.[4]

## Quellen und Anschlussmöglichkeiten

1. Neidigh, J. W., Fesinmeyer, R. M. & Andersen, N. H. (2002): *Designing a 20-residue protein.* Nature Structural Biology 9, 425–430. [DOI](https://doi.org/10.1038/nsb798) · [PDB 1L2Y](https://www.rcsb.org/structure/1L2Y).
2. [RCSB PDB 3HS4: Human carbonic anhydrase II complexed with acetazolamide](https://www.rcsb.org/structure/3HS4), mit experimenteller Methode, Liganden und Primärpublikation.
3. [RCSB PDB 2H4N: H94N carbonic anhydrase II complexed with acetazolamide](https://www.rcsb.org/structure/2H4N), mit experimenteller Methode und Primärpublikation.
4. Eigene Lernmaterialien: [GPL-Einstieg und Forschungswege](https://github.com/ekerzendorfer/GENLAB/blob/961d9a527c74e8d4165d00126757917279cdc99b/previews/gpl-v0.1g/index.html), [GENLAB-Dokumentation](https://github.com/ekerzendorfer/GENLAB/blob/961d9a527c74e8d4165d00126757917279cdc99b/README.md), [PROTEINLABOR-Dokumentation](https://github.com/ekerzendorfer/PROTEINLABOR/blob/3ffeffabe4f61f2bc445977c0f510c56e236878d/README.md).
5. [Sürün et al. (2020), Genes 11, 511](https://doi.org/10.3390/genes11050511), Abschnitt 3.4 und Abb. 3B–C zum Fluoreszenzwechsel.

Weiter zur [Wirkstoffbindung im COX-LABOR](cox-labor.md) oder zurück zum [Einstieg zu Teil 3](../teil-3.md).
