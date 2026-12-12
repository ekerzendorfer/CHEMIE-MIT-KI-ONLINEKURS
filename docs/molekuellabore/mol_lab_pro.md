# MOLLAB PRO – zeichnen, betrachten und messen

**[MOLLAB PRO öffnen](https://ekerzendorfer.github.io/MOLLAB_PRO/)** · [Zur Molekülwerkstatt](index.md)

MOLLAB PRO verbindet einen 2D-Moleküleditor mit drehbaren 3D-Modellen. Es eignet sich, um eine Struktur aus der Werkstatt zunächst selbst zu untersuchen oder eine eigene Struktur zu zeichnen.

## Vom Strukturbild zum räumlichen Modell

1. Öffne das Molekül über den Link in der Werkstatt oder zeichne es im 2D-Editor. Prüfe Bindungen, Ladungen und gegebenenfalls Stereochemie.
2. Übernimm die Zeichnung mit **Start** und wähle **3D-Modell A erzeugen**. Die räumliche Struktur wird von einem externen Dienst geladen.
3. Drehe das Modell. Vergleiche Strukturformel und räumliche Anordnung; wechsle bei Bedarf die Darstellung.
4. Mit **PubChem-3D laden** kannst du ein zweites Modell hinzufügen. Die Ansichten **Nebeneinander** und **Überlagerung** helfen beim Vergleich.
5. Nutze Abstand- und Winkelmessungen für eine konkrete Frage. Sichere eine geeignete Ansicht als PNG und notiere deine Beobachtung in der Werkstatt.

Die App benötigt Internetzugang für die eingebundenen Komponenten und Datenquellen. Ein externer Dienst kann für ein Molekül keine 3D-Struktur liefern; die 2D-Zeichnung bleibt dennoch ein sinnvoller Ausgangspunkt.

## Was bedeutet die Überlagerung?

Bei geeigneter Atomzuordnung richtet die App beide Modelle durch Verschieben und Drehen möglichst gut aufeinander aus. Der **Schweratom-RMSD** beschreibt anschließend ihre geometrische Abweichung in Ångström. Die automatische Zuordnung ist auf 36 Schweratome begrenzt; wenn sie nicht zuverlässig gelingt, wird kein RMSD ausgegeben.

Ein kleiner RMSD bedeutet, dass die zugeordneten Atome nach dieser Ausrichtung nahe beieinander liegen. Er belegt weder gleiche Energie noch gleiche biologische Wirkung. Durch Drehen allein lassen sich echte Enantiomere nicht zur Deckung bringen; auch die Stereochemie externer 3D-Modelle muss geprüft werden.

## Ein kurzer Untersuchungsauftrag

Öffne **[Cyclohexan in der Werkstatt](https://ekerzendorfer.github.io/MOLEKUELWERKSTATT/?case=MW-024#aufgabe)** und übernimm es in MOLLAB PRO. Vergleiche das gezeichnete Sechseck mit der erzeugten 3D-Struktur. Beschreibe, woran du erkennst, dass der Ring nicht in einer Ebene liegt. Für den gezielten Vergleich von vier Ringformen geht es anschließend in das [Lernlabor](cyclohexan.md).

## Herkunft und Grenzen

Die externen Modelle stammen vom **NCI Chemical Identifier Resolver** bzw. aus **PubChem**. Diese 3D-Koordinaten sind nicht automatisch experimentelle Referenzgeometrien oder quantenchemisch optimierte Strukturen. Die Moleküldeskriptoren werden mit RDKit.js ermittelt.

MOLLAB PRO führt keine lokale Kraftfeldminimierung oder freie Konformersuche durch. Für diese Fragen steht das [MOL_LAB – Rechenlabor](mol_lab_scientific.md) bereit. Der Vergleich zweier freier Molekülmodelle ist auch kein Docking an ein Protein.

Beim Aufruf aus der Werkstatt werden Molekül und Aufgabenbezug übergeben. Eigene Notizen und Messergebnisse trägst du selbst in dein Forschungsprotokoll ein.

**Quelle:** [MOLLAB-PRO-Dokumentation](https://github.com/ekerzendorfer/MOLLAB_PRO/blob/main/README.md), einschließlich der dort angegebenen Datenquellen und Modellgrenzen.
