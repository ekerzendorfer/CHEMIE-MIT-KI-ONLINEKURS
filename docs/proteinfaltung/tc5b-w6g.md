# TC5b/W6G – was verändert ein Basenaustausch?

**Was folgt sicher aus dem genetischen Code, und was lässt sich erst durch weitere Untersuchungen klären?** An dieser Frage orientiert sich der Forschungsweg. Er verbindet ein überschaubares Miniprotein mit einer experimentellen Referenz und zwei vorbereiteten KI-Modellen.

[TC5b mit vorbereiteten Daten erforschen](https://ekerzendorfer.github.io/GENLAB/versions/v0.2a.7-d1/index.html?example=tc5b#tc5bGuide){ .md-button .md-button--primary }
[Zur Übersicht der GEN-PROTEINWERKSTATT](gen-proteinwerkstatt.md){ .md-button }

!!! info "Vor dem Start"
    Der Weg eignet sich für die Sekundarstufe II. Grundkenntnisse zu Codons, Aminosäuren und Peptidbindungen sind hilfreich. Alle benötigten Strukturen sind vorbereitet: Für die fünf Stationen brauchst du weder ein Colab-Konto noch einen eigenen KI-Rechenlauf. Halte deine Vermutung und Auswertung im Forschungsprotokoll fest.

## Das Beispiel und seine Datenquellen

**TC5b** ist ein gezielt entworfenes Miniprotein aus 20 Aminosäuren. Es gehört zu den Trp-cage-Peptiden. Der Name verweist auf die Umgebung eines Tryptophanrests, der im gefalteten Protein zwischen anderen Seitenketten liegt. Die Struktur wurde mit Lösungs-NMR untersucht.[1, 2]

| Bezeichnung im Lernweg | Datenquelle | Was untersucht wird |
|---|---|---|
| **Ausgangsform A: TC5b** | Aminosäurefolge `NLYIQWLKDGGPSSGRPPPS` | Die gemeinsame Ausgangsfolge für Übersetzung, Referenz und KI-Modell |
| **NMR-Referenz** | PDB **1L2Y**, Kette **A**, **Modell 1** | Ein aus experimentellen NMR-Daten bestimmtes Strukturmodell |
| **KI-Modell A** | Vorbereiteter ColabFold-Lauf für TC5b | Die Vorhersage für die Ausgangsform |
| **KI-Modell B: W6G** | Vorbereiteter ColabFold-Lauf für `NLYIQGLKDGGPSSGRPPPS` | Die Vorhersage nach Austausch von Tryptophan gegen Glycin an Position 6 |

Die in GENLAB verwendete Basenfolge ist **eine mögliche synthetische Codierung** von TC5b. Sie ist kein nachgewiesenes natürliches Gen. Deshalb wird sie im Fragmentmodus gelesen: Der erste Rest ist Asparagin; ein zusätzliches Start-Methionin wird nicht vorangestellt.[5]

Auch die NMR-Referenz ist ein Modell, das anhand von Messdaten bestimmt wurde. Im PDB-Eintrag sind **38 NMR-Modelle** hinterlegt. Modell 1 wurde für den festen Vergleich ausgewählt; seine Nummer ist kein Qualitätsrang. Die Modelle sind weder Einzelbilder eines Faltungsfilms noch gemessene Gleichgewichtshäufigkeiten.[2, 5]

## Station 1 – Übersetzen

Öffne den Forschungsweg und wähle **„TC5b laden und RNA ansehen“**. Die App zeigt die mRNA-Codons und die zugehörigen Aminosäuren.

1. Suche **Codon 6, UGG**, und klicke es an. Welcher Aminosäurerest gehört dazu?
2. Vergleiche die ersten sechs Codons mit der Aminosäurefolge. Achte auf die Leserichtung und die Dreiergruppen.
3. Erkläre, weshalb das Stoppcodon am Ende keinen 21. Aminosäurerest liefert.
4. Blende bei Bedarf die **2D-Peptidstruktur** ein. Suche die Peptidbindungen und den Seitenrest an Position 6.

**Für das Protokoll:** Notiere eine Aussage, die sich allein aus der Codontabelle ableiten lässt. Die Übersetzung erfolgt nach festgelegten Regeln des genetischen Standardcodes; sie benötigt keine KI-Vorhersage.[3]

## Station 2 – Am Experiment prüfen

Wähle **„KI A und NMR-Referenz vergleichen“**. Beide Strukturen beziehen sich auf die gleiche Aminosäurefolge. Zur Überlagerung werden die räumlichen Koordinaten möglichst gut aufeinander ausgerichtet.

1. Betrachte zunächst die Gesamtform des Rückgrats. Welche Abschnitte stimmen gut überein, wo erkennst du Abweichungen?
2. Suche die markierte Position 6. Vergleiche dort auch die Seitenketten.
3. Notiere den angezeigten **Cα-RMSD** und die beiden verglichenen Quellen.

Der RMSD fasst die Abstände der zugeordneten Cα-Atome nach der Ausrichtung zu einer Zahl zusammen. Ein kleiner Wert beschreibt eine geringe geometrische Abweichung dieses Strukturpaars. Er misst weder die Aktivität des Proteins noch seine Stabilität. Welche Atome ausgewählt und wie sie zugeordnet wurden, gehört deshalb zur Angabe dazu.[5]

**Für das Protokoll:** Formuliere, wie gut diese konkrete Vorhersage mit der gewählten NMR-Referenz übereinstimmt. Daraus folgt noch keine allgemeine Aussage über die Genauigkeit von AlphaFold bei anderen Proteinen oder Varianten.

## Station 3 – Vermuten

Die Variante **W6G** ersetzt Tryptophan (**W**) an Position **6** durch Glycin (**G**). Tryptophan trägt eine große aromatische Seitenkette; bei Glycin besteht der Seitenrest aus einem Wasserstoffatom. Der chemische Unterschied ist erheblich, obwohl sich in unserer synthetischen Codierung nur eine Base ändert.

**Formuliere deine Vermutung, bevor du das Modell B betrachtest:** Welche Kontakte könnten entfallen? Welche Auswirkungen erwartest du auf die räumliche Anordnung? Begründe deine Erwartung mit den Seitenketten und ihren Nachbarschaften im Ausgangsmodell.[1]

Wähle anschließend **„W6G einsetzen und RNA ansehen“**. Prüfe den Austausch:

| Ebene | Ausgangsform A | Variante B |
|---|---|---|
| Codierende DNA, Codon 6 | TGG | GGG |
| mRNA, Codon 6 | UGG | GGG |
| Aminosäure an Position 6 | Tryptophan, Trp, W | Glycin, Gly, G |

In diesem Beispiel betrifft der Austausch **T → G die DNA-Position 16**. Der Leserahmen bleibt erhalten. Alle übrigen Aminosäuren sind gleich.[3, 5]

Der aufklappbare Zusatzversuch mit einer eingefügten oder entfernten Base kann danach zeigen, warum ein Basenaustausch und eine Verschiebung des Leserasters unterschiedliche Folgen haben. Für den Strukturvergleich in Station 4 kehrst du zur vorbereiteten W6G-Variante zurück.

## Station 4 – Modelle vergleichen

Wähle **„KI A und W6G-Modell vergleichen“**. Jetzt werden **zwei KI-Vorhersagen** überlagert. Dieser Vergleich ist ein anderer als in Station 2: Für W6G wird in diesem Lernweg keine experimentelle Struktur als Referenz verwendet.

1. Vergleiche die Gesamtform und die Umgebung von Position 6 mit deiner Vermutung.
2. Notiere den Cα-RMSD zwischen A und B. Formuliere, was diese Zahl beschreibt.
3. Betrachte das **pLDDT-Diagramm**. Vergleiche Position 6 mit zwei weiter entfernten Positionen. Unterscheiden sich die Werte nur an der geänderten Stelle?
4. Prüfe, ob deine Beobachtung für einen einzelnen Bereich oder für das gesamte Modell gilt.

**pLDDT** beschreibt das vom Modell geschätzte lokale Vertrauen in die vorhergesagte Struktur. Höhere Werte sprechen für höheres Vertrauen in die jeweilige lokale Anordnung. Sie sind keine gemessenen gefalteten Anteile und keine Wahrscheinlichkeiten dafür, dass ein Protein biologisch funktioniert. Auch ein niedriger Wert beweist keine Entfaltung.[4]

**Für das Protokoll:** Trenne die beobachtete Strukturabweichung vom Modellvertrauen. Eine Änderung beider Größen macht die Variante zu einer interessanten Forschungsfrage; eine experimentelle Stabilitätsmessung wird damit nicht ersetzt.

## Station 5 – Begründen

Schreibe drei kurze Absätze:

1. **Aus dem Code folgt …** Beschreibe den Basen- und Aminosäureaustausch.
2. **Die vorliegenden Modelle zeigen …** Nenne die beiden Vergleiche, deine Beobachtungen und die Rolle von RMSD und pLDDT.
3. **Für eine Aussage zur Stabilität fehlt …** Schlage eine passende experimentelle Prüfung vor. Beispielsweise könnten gefaltete Anteile beider Peptide unter gleichen Bedingungen in Abhängigkeit von der Temperatur untersucht werden.

Kehre anschließend zu deiner Vermutung aus Station 3 zurück. Wurde sie durch die Modellbeobachtung gestützt? Welche Teile bleiben offen? **Eine Vorhersage, die zur eigenen Erwartung passt, ist noch keine experimentelle Bestätigung.**

??? note "Vergleichswerte und Hinweise zur Auswertung – nach der eigenen Untersuchung öffnen"

    Die folgenden Zahlen gehören zu den vorbereiteten Rechnungen. Sie sind keine allgemeinen Kennwerte von TC5b oder W6G.[5]

    | Vergleich oder Modell | Wert | Bedeutung |
    |---|---:|---|
    | KI-Modell A gegen 1L2Y, Kette A, Modell 1 | Cα-RMSD **0,69 Å** | Abweichung von der ausgewählten experimentellen Referenz |
    | KI-Modell A gegen KI-Modell B | Cα-RMSD **3,10 Å** | Abweichung zwischen zwei Vorhersagen |
    | KI-Modell A | mittlerer pLDDT **94,89** | Gemitteltes Modellvertrauen dieses Laufs |
    | KI-Modell B | mittlerer pLDDT **65,79** | Gemitteltes Modellvertrauen dieses Laufs |

    Beide RMSD-Werte beziehen sich auf **20 zugeordnete Cα-Paare** nach Ausrichtung. Der zweite Wert prüft B nicht gegen ein W6G-Experiment. Das Mittel des pLDDT ersetzt zudem nicht den Blick auf die einzelnen Positionen.

    Eine angemessene Schlussfolgerung lautet: Die TC5b-Vorhersage stimmt im gewählten Rückgratvergleich gut mit der NMR-Referenz überein. Das berechnete W6G-Modell weicht davon ab und hat ein geringeres Modellvertrauen. Ob und in welchem Ausmaß W6G unter bestimmten Bedingungen stabil gefaltet vorliegt, ist damit nicht gemessen.

    Ein anderes NMR-Modell aus dem Ensemble oder ein neuer KI-Lauf kann andere Vergleichswerte ergeben. Für eine nachvollziehbare Auswertung müssen Referenz, Modelllauf und Atomzuordnung festgehalten werden.

## Weiterarbeiten

Wer anschließend eine eigene Sequenz berechnen möchte, findet den Zugang und die nötigen Schritte im Abschnitt [„Eigene Sequenz untersuchen“](gen-proteinwerkstatt.md#freiwillige-vertiefung-eine-eigene-sequenz-untersuchen). Die vorbereitete Untersuchung bleibt davon unabhängig.

Im [H94N-Weg der GEN-PROTEINWERKSTATT](gen-proteinwerkstatt.md#3-was-verandert-eine-mutation-h94n) wird die Frage nach Struktur und Funktion anhand zweier experimenteller Strukturen weitergeführt. Im [COX-LABOR](cox-labor.md) richtet sich der Blick auf die Bindung eines kleinen Wirkstoffmoleküls an ein Enzym.

## Quellen und Daten

1. Neidigh, J. W., Fesinmeyer, R. M. & Andersen, N. H. (2002): *Designing a 20-residue protein.* Nature Structural Biology 9, 425–430. [DOI: 10.1038/nsb798](https://doi.org/10.1038/nsb798).
2. [RCSB PDB 1L2Y](https://www.rcsb.org/structure/1L2Y): NMR Structure of Trp-Cage Miniprotein Construct TC5b; Kette A, 20 Reste, 38 eingereichte Modelle. Der Lernweg verwendet Modell 1.
3. NCBI: [The Standard Genetic Code, Tabelle 1](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi#SG1).
4. Tunyasuvunakool, K. et al. (2021): *Highly accurate protein structure prediction for the human proteome.* Nature 596, 590–596. [DOI: 10.1038/s41586-021-03828-1](https://doi.org/10.1038/s41586-021-03828-1). Ergänzend: [EMBL-EBI zu Stärken und Grenzen von AlphaFold 2](https://www.ebi.ac.uk/training/online/courses/alphafold/an-introductory-guide-to-its-strengths-and-limitations/strengths-and-limitations-of-alphafold/).
5. Eigene Unterrichtsdaten: [GENLAB V0.2a.7-D1 mit den vorbereiteten Modellen](https://github.com/ekerzendorfer/GENLAB/blob/961d9a527c74e8d4165d00126757917279cdc99b/versions/v0.2a.7-d1/index.html); [festgehaltene Ergebniswerte der Artikelgrundlage](https://github.com/ekerzendorfer/GENLAB/blob/f914101b87559f22f154a3a316d9cea29cdd0ae1/data/tc5b/fold/comparison.json). Die angegebenen Werte stimmen in beiden Fassungen überein.

[Zurück zum Einstieg zu Teil 3](../teil-3.md)
