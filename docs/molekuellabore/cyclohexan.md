# Cyclohexan – vier Ringformen untersuchen

**Forschungsweg MW-024 · Beispiel aus „CHEMIE mit KI“, Teil 3**

Ein gezeichnetes Sechseck ist schnell zu erkennen. Über die räumliche Gestalt des Cyclohexans sagt es zunächst wenig aus. In diesem Forschungsweg untersuchst du, warum der Ring gefaltet ist und weshalb die unterschiedlichen Ringformen nicht energetisch gleichwertig sind.

**[MW-024 in der Molekülwerkstatt starten](https://ekerzendorfer.github.io/MOLEKUELWERKSTATT/?case=MW-024#aufgabe)** · [Lernlabor in Colab öffnen](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB_DIDACTIC/blob/main/MOL_LAB_DIDACTIC_v0_4_2.ipynb)

## 1. Vermuten: ein flacher oder ein gefalteter Ring?

Skizziere Cyclohexan und überlege, wie die Bindungen an einem gesättigten Kohlenstoffatom räumlich angeordnet sind. Welche Schwierigkeiten könnten entstehen, wenn alle sechs Ring-C-Atome in einer Ebene liegen?

Notiere deine Vermutung in der Werkstatt. Falls ein Molekülbaukasten vorhanden ist, baue einen Ring und versuche, ihn ohne Kraftaufwand flach zu legen. Alternativ öffnest du das Molekül über **In 2D/3D betrachten** in MOLLAB PRO, erzeugst das 3D-Modell und drehst es.

## 2. Untersuchen: die vier Modelle im Lernlabor

1. Öffne DIDACTIC und wähle in Colab **Laufzeit → Alle ausführen**.
2. Wähle **Konformere → Cyclohexan**.
3. Klicke **Molekül analysieren**, anschließend **Konformere berechnen**.
4. Drehe zunächst **Sessel** und **Wanne**. Vergleiche danach **Twist-Boat** und **Halbsessel**.
5. Lies die relativen Energien und die Spalte zur Einordnung ab.

Für die Grundaufgabe genügen drei kurze Beobachtungen:

- Woran erkennst du, dass Sessel und Wanne räumlich gefaltet sind?
- Welche Form liegt in der Tabelle bei 0 kcal/mol, welche besitzt den höchsten relativen Wert?
- Welche Formen werden als Minima bezeichnet, welche nicht?

Winkelmessungen und die Bestimmung einer Ebene aus Atomkoordinaten sind für diesen Weg nicht erforderlich.

## 3. Deuten: warum ist der Sessel günstig?

Formuliere zuerst selbst eine Erklärung. Betrachte dabei sowohl die Bindungswinkel als auch die Stellung benachbarter C–H-Bindungen. Lies anschließend die Erläuterung in der Werkstatt und prüfe, ob du deine Begründung ergänzen musst.

| Ringform | Chemische Einordnung | Bedeutung für den Vergleich |
|---|---|---|
| **Sessel** | Energieminimum mit annähernd tetraedrischen Winkeln und weitgehend gestaffelten benachbarten Bindungen | Günstigste Referenz; ihr relativer Wert wird auf null gesetzt. |
| **Twist-Boat** | Höheres lokales Minimum | Das Verdrehen verringert ungünstige Wechselwirkungen gegenüber der Wanne. |
| **Wanne** | Sattelgeometrie, kein lokales Minimum | Ekliptische Bindungsstellungen und nahe „Flaggenmast“-H-Atome tragen zur ungünstigeren Energie bei. |
| **Halbsessel** | In DIDACTIC eine geometrisch eingeschränkte Referenz für eine hochenergetische Ringform | Hilft beim Nachdenken über die Ringinversion; der berechnete Wert ist keine bestimmte Aktivierungsbarriere. |

**Was wurde gerechnet?** Die App behandelt die gezielt vorbereiteten Geometrien mit dem MMFF-Kraftfeld und vergleicht relative Potentialenergien. Der Halbsessel wird mit geometrischen Einschränkungen erzeugt; eine Suche nach einem exakten Übergangszustand samt Frequenzprüfung wird nicht durchgeführt. Vier Modellbilder bedeuten daher nicht vier stabile Minima.

## 4. Sichern: eine begründete Aussage formulieren

Ergänze dein Protokoll mit zwei bis drei Sätzen:

> „Die Sesselstruktur ist günstig, weil … . Der Vergleich mit … zeigt … . Aus den angegebenen Energien kann ich jedoch nicht unmittelbar … bestimmen.“

Halte fest, dass die Zahlen **Modellpotentiale** sind. Sie sind keine gemessenen freien Energien und liefern für sich allein weder Konformeranteile in einer Lösung noch eine nachgewiesene Ringinversionsbarriere. Exportiere dein eigenes Protokoll aus der Werkstatt.

## Freiwillige Vertiefung: was findet eine freie Minimasuche?

**[MOL_LAB mit vorbereitetem Cyclohexan öffnen](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB/blob/main/MOL_LAB_MW024.ipynb)**

Starte das Rechenlabor und untersuche die Konformersuche. Vergleiche die gefundenen Formen mit den vier Referenzen aus DIDACTIC. Ein mögliches Ergebnis sind Sessel und zwei räumlich verschiedene Twist-Boat-Formen gleicher Energie.

**Zusatzfrage:** Warum erscheinen Wanne und Halbsessel bei einer gewöhnlichen Minimierung nicht als zusätzliche stabile Konformere? Was ändert ein größeres Energiefenster daran?

Das Energiefenster wählt unter den gefundenen Minima aus. Es verwandelt die Suche nicht in einen Torsionsscan oder eine Übergangszustandssuche. Dass weniger Formen erscheinen als im geführten Vergleich, kann deshalb eine Folge der unterschiedlichen Fragestellung sein.

[Mehr zum Rechenlabor](mol_lab_scientific.md) · [Weitere Forschungswege](lernpfade.md) · [Zurück zu Teil 3](../teil-3.md)

## Quellen und Modellbeschreibung

- [MOLEKÜLWERKSTATT: Aufgabe MW-024](https://github.com/ekerzendorfer/MOLEKUELWERKSTATT/blob/main/data/learning_paths.json)
- [DIDACTIC: Cyclohexan-Vierervergleich und Einordnung des Halbsessels](https://github.com/ekerzendorfer/MOL_LAB_DIDACTIC/blob/main/README.md)
- [MOL_LAB: freie Konformersuche und Grenzen des Energiefensters](https://github.com/ekerzendorfer/MOL_LAB/blob/main/README.md)
