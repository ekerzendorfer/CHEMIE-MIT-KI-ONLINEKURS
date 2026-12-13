# Wie wird aus Grün Blau?

**Forschungsweg 4 · GEN-PROTEINLABOR**

Eine Zelle leuchtet bei geeigneter Anregung grün. Nach einer Änderung im Gen für das fluoreszierende Protein zeigen manche Zellen ein blaues Signal. Andere leuchten in beiden Farben. Wie lässt sich das erklären?

[Fluoreszenz-Lernweg starten](https://ekerzendorfer.github.io/GENLAB/previews/gpl-v0.1g/fluoreszenz/index.html){ .md-button .md-button--primary }
[Alle vier Forschungswege](gen-proteinwerkstatt.md){ .md-button }

!!! info "Für den Unterricht · Sekundarstufe II"
    Du brauchst die Codontabelle und Grundkenntnisse zum Aufbau von Proteinen. Die App enthält einen simulierten Basenaustausch, zwei experimentelle Strukturmodelle und einen Ausschnitt aus der Originalarbeit. Ein eigener KI-Rechenlauf ist freiwillig. Halte deine Vorhersagen fest, bevor du die Auswertung öffnest.

## 1. Was leuchtet unmittelbar nach der Änderung?

Die Arbeitsgruppe um D. Sürün untersuchte mit einem CRISPR-Baseneditor eine Änderung im Gen für ein grün fluoreszierendes Protein. Ein solches Protein dient als **Reporter**. Sein Leuchten macht einen Vorgang in einer Zelle messbar.

Betrachte das Schema unter **„CRISPR verstehen“**. Unterscheide die DNA, die neu gebildete Aminosäurekette und bereits vorhandene Proteinmoleküle. Welche dieser drei Größen verändert sich zuerst? Skizziere, was du unmittelbar danach und was du einige Zeit später erwartest.

??? success "Zur Auswertung"
    Bereits gebildete grüne Proteinmoleküle behalten zunächst ihren Chromophor. Erst wenn die Zelle nach der veränderten Vorlage neue Proteine gebildet hat und deren Chromophor gereift ist, kann das neue Signal auftreten. Die Fluoreszenz hängt daher auch vom Beobachtungszeitpunkt ab.

## 2. Was verrät die Codontabelle?

Vergleiche in der Simulation die beiden angezeigten mRNA-Codons. Ordne ihnen mithilfe der Codontabelle die Aminosäuren zu. Zeichne die beiden Seitenketten und kennzeichne ihre aromatischen Ringe. Welche Aussage über die Leuchtfarbe findest du in der Codontabelle?

??? success "Zur Auswertung"
    An die Stelle von Tyrosin tritt Histidin. Die Kurzbezeichnung **Y66H** folgt der üblichen GFP-Nummerierung. In der vollständigen EGFP-Sequenz der App liegt dieser Rest wegen eines zusätzlichen Valins am Anfang an Position 67. Der genetische Code liefert die Zuordnung der Aminosäuren. Welche Wellenlängen das fertige Protein aussendet, bleibt offen.

## 3. Wo entsteht die Farbe?

Wähle zuerst **„Ganzes Protein“**, dann **„Chromophor vergrößern“**. Im Inneren des fassförmigen Proteins reagieren drei benachbarte Aminosäurereste miteinander. Dabei entsteht die lichtabsorbierende und fluoreszierende Gruppe, der **Chromophor**.

1. Vergleiche **4EUL** und **1BFP**. Zähle jeweils die Atome im seitlich abstehenden aromatischen Ring. Achte auf die blau dargestellten Stickstoffatome.
2. Erkläre, weshalb ein ähnlich gefaltetes Protein einen chemisch anderen Chromophor enthalten kann.
3. Überlege mithilfe von E = hc/λ, bei welcher der beiden Farben die ausgesandten Photonen energiereicher sind.

??? success "Zur Auswertung"
    Der von Tyrosin stammende Sechsring in 4EUL besteht aus Kohlenstoffatomen. Im fünfgliedrigen Imidazolring des Histidins in 1BFP sitzen zwei Stickstoffatome. Der unterschiedliche Aufbau verändert das konjugierte Elektronensystem. Auch die Umgebung beeinflusst die Energien der elektronischen Zustände. Blaues Licht hat die kürzere Wellenlänge und damit die höhere Photonenenergie.

    **Grenze des Vergleichs** – In 4EUL entsteht der Chromophor aus Thr–Tyr–Gly, in 1BFP aus Ser–His–Gly. Die blaue Variante trägt unter anderem auch den Austausch Y145F. Die beiden Röntgenstrukturen zeigen verwandte Proteine und eignen sich zum Ringvergleich. Sie bilden kein Vorher-nachher-Paar des Zellversuchs.

## 4. Welche Zellen liefern zwei Signale?

In der Studie trugen die Zellen zwei Kopien des Reportergens. Nimm für die Modellzelle an, dass beide Kopien abgelesen werden und die neu gebildeten Proteine ausgereift sind. Zeichne ein Diagramm mit dem grünen Signal auf der waagrechten und dem blauen auf der senkrechten Achse.

| Modellzelle | Dein Auftrag |
|---|---|
| Beide Kopien unverändert | Trage die erwartete Lage eines Messpunkts ein. |
| Eine Kopie verändert | Markiere beide erwarteten Signalstärken qualitativ. |
| Beide Kopien verändert | Zeichne den dritten Punkt und begründe seine Lage. |

Vergleiche deine Skizze mit **„Modellzelle messen“**. Öffne anschließend **„Mit dem Originalversuch vergleichen“**. In der Durchflusszytometrie wird das Fluoreszenzsignal für viele einzelne Zellen erfasst. Suche in Abb. 3B der [Originalarbeit](https://doi.org/10.3390/genes11050511) zuerst die Kontrollgruppe und dann die Zellen mit zwei Signalen.

??? success "Messdaten lesen"
    Die Kontrollzellen liegen überwiegend rechts unten. Ein starkes blaues Signal bei schwachem Grün liegt links oben, ein Doppelsignal rechts oben. Im gezeigten Einzelversuch lieferten **38,4 %** nur ein blaues Signal und **41,7 %** beide Signale. Abb. 3C fasst drei unabhängige Versuche zusammen.

    Das Doppelsignal passt zu einer veränderten und einer unveränderten Genkopie. Der Messpunkt allein verrät die Basenfolge der beiden Kopien noch nicht. Welche zusätzliche Untersuchung könnte diese Deutung prüfen?

## Kann AlphaFold die Leuchtfarbe vorhersagen?

Bei der freiwilligen ColabFold-Vertiefung vergleichst du Modelle der Aminosäureketten vor der chemischen Reifung des Chromophors. Aus ihrer räumlichen Überlagerung lässt sich kein Emissionsspektrum ablesen. Eine Fluoreszenzmessung prüft die Farbe. Für eine theoretische Berechnung der Emission müsste auch die elektronische Struktur des gereiften Chromophors in seiner Umgebung berücksichtigt werden.

**Für dein Forschungsprotokoll** – Schreibe je einen Satz, den du mit der Codontabelle, mit den Röntgenstrukturen und mit den Messpunkten in Abb. 3B begründen kannst. Welcher Satz bliebe auch dann belegt, wenn beide KI-Modelle praktisch deckungsgleich wären?

## Quellen und Anschluss

- [Sürün et al. (2020), Genes 11, 511](https://doi.org/10.3390/genes11050511), Abschnitt 3.4 und Abb. 3B–C. Der Ausschnitt in der App stammt aus dieser Arbeit.
- [PDB 4EUL – grünes EGFP](https://www.rcsb.org/structure/4EUL) und [PDB 1BFP – blaue Vergleichsvariante](https://www.rcsb.org/structure/1BFP).
- [GenBank U55762.1](https://www.ncbi.nlm.nih.gov/nuccore/U55762.1) als Sequenzreferenz der Lernanwendung.

Vergleiche mit [TC5b/W6G](tc5b-w6g.md). Welche experimentelle Beobachtung steht dir dort für die Variante noch nicht zur Verfügung?
