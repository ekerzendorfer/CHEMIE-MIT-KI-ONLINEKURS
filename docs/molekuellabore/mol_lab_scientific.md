# MOL_LAB – Rechenlabor

**[MOL_LAB in Colab öffnen](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB/blob/main/MOL_LAB.ipynb)** · [Zur Molekülwerkstatt](index.md)

Im Rechenlabor lässt sich untersuchen, wie ein gewähltes Berechnungsverfahren eine Molekülgeometrie verändert. Es ergänzt die vorbereiteten Vergleiche im [Lernlabor](mol_lab_didactic.md) um eigene Optimierungen, Konformersuchen und Geometriemessungen. In älteren Kursmaterialien wurde es als „MOL_LAB scientific“ bezeichnet.

## Start und erste Rechnung

1. Öffne das Colab-Notebook. Im Startbereich kannst du einen SMILES und Molekülnamen vorgeben oder das vorbereitete Beispiel verwenden.
2. Führe die Zelle **START MOL_LAB** aus und warte, bis die Oberfläche erscheint. Folge gegebenenfalls den Anmelde- und Laufzeithinweisen von Colab.
3. Erzeuge zunächst eine 2D-Darstellung, dann ein **3D-Modell**. Prüfe, ob die eingegebene Struktur stimmt.
4. Optimiere mit **MMFF/UFF**. Vergleiche die Geometrie vor und nach der Rechnung und halte Methode sowie Bedingungen fest.
5. Nutze die Konformersuche oder das Panel **Geometrie messen**, wenn die Fragestellung dies erfordert.

Kraftfelder beschreiben die Energie näherungsweise über Beiträge etwa für Bindungen, Winkel und Torsionen. Eine Minimierung sucht eine günstigere Geometrie innerhalb dieses Modells. Sie ist keine KI-Vorhersage und liefert nicht automatisch die Struktur in einer bestimmten Lösung oder Proteinbindungstasche.

## Konformersuche: unterschiedliche lokale Minima

MOL_LAB erzeugt mehrere Startgeometrien, minimiert sie und vergleicht die erhaltenen Strukturen. Angezeigt werden höchstens zehn geometrisch unterschiedliche lokale Minima. Zahl der Startgeometrien, Energiefenster und Auswahlmodus lassen sich verändern.

Ein größeres Energiefenster kann weitere bereits gefundene Minima einschließen. Es erzeugt keine beliebigen ungünstigen Drehstellungen und ersetzt keine Suche nach Übergangszuständen. Auch die gefundenen Minima sind eine Stichprobe; ihre Anzahl ist keine vollständige Zählung aller möglichen Konformationen.

**Beispiel Cyclohexan:** Sessel und Twist-Boat können als Minima auftreten; zwei räumlich unterschiedliche Twist-Boat-Formen können dieselbe Energie besitzen. Wanne und Halbsessel gehören zum gezielten Referenzvergleich in DIDACTIC und werden von einer freien Minimasuche nicht als stabile Formen ausgegeben.

[Vorbereitetes Cyclohexan-Notebook öffnen](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB/blob/main/MOL_LAB_MW024.ipynb) · [Geführte Cyclohexan-Aufgabe](cyclohexan.md)

## Geometrie messen

Im Messpanel werden die Atome über nummerierte Auswahllisten festgelegt. Zwei Atome bestimmen einen Abstand, drei aufeinanderfolgende gebundene Atome einen Bindungswinkel und vier einen Torsionswinkel. Ein eigenes 3D-Fenster markiert die Auswahl. Als Quelle kann das aktuelle Modell oder ein bereits berechneter Konformer dienen.

Ein sinnvoller Auftrag lautet beispielsweise: Vergleiche bei Butan die zentrale Torsion in anti- und gauche-Anordnung. Begründe den geometrischen Unterschied, bevor du die Energiewerte heranziehst.

## Freiwillige Vertiefung

Mit **xTB-GFN2** steht ein weiteres, näherungsweise quantenchemisches Verfahren zur Verfügung. Ein Methodenvergleich kann zeigen, ob und wie sich Geometrien verändern. Eine aufwendigere Rechnung ist nicht allein deshalb für jede Frage zutreffender: Modellannahmen, Ladung, Stoffform und Umgebung müssen zur Untersuchung passen.

Energien verschiedener Moleküle oder verschiedener Methoden lassen sich nicht ohne gemeinsame Bezugsdefinition unmittelbar gegeneinander ausspielen. Relative Kraftfeldenergien sind zudem keine experimentellen freien Energien, Konformeranteile oder nachgewiesenen Aktivierungsbarrieren.

## Ergebnis sichern

Notiere Molekül, Methode, untersuchte Geometrien und die Aussage, die dein Vergleich tatsächlich stützt. Übernimm die wesentlichen Befunde in das eigene Protokoll der Werkstatt. Für Abbildungen kann bei Problemen mit dem PNG-Export ein **3D-HTML-Export** geöffnet und anschließend aufgenommen werden.

**Quelle:** [MOL_LAB-Dokumentation](https://github.com/ekerzendorfer/MOL_LAB/blob/main/README.md), insbesondere Konformersuche, Geometriemessung und Grenzen der freien Minimasuche.
