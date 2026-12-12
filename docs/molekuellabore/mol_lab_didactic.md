# MOL_LAB Didactic – Lernlabor

**[Lernlabor in Colab öffnen](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB_DIDACTIC/blob/main/MOL_LAB_DIDACTIC_v0_4_2.ipynb)** · [Zur Molekülwerkstatt](index.md)

Das Lernlabor bietet vorbereitete Vergleiche zu Molekülstruktur, Stoffeigenschaften und Reaktivität. Die [MOLEKÜLWERKSTATT](https://ekerzendorfer.github.io/MOLEKUELWERKSTATT/) stellt dazu Forschungsfragen und begleitet die eigene Auswertung. Wer gezielt eine Funktion oder ein zusätzliches Beispiel nutzen möchte, kann das Lernlabor auch direkt öffnen.

## Start in Google Colab

1. Öffne das Notebook über den Link oben. Folge gegebenenfalls den Anmelde- und Laufzeithinweisen von Colab.
2. Wähle **Laufzeit → Alle ausführen** beziehungsweise **Runtime → Run all**. Beim Start werden die benötigten Pakete geladen.
3. Warte, bis die Bedienoberfläche am Ende des Notebooks erscheint.
4. Wähle Modul und Beispiel entsprechend der Anleitung in der Werkstatt. Ein aus der Werkstatt geöffneter Colab-Tab übernimmt die Auswahl nicht automatisch.

Für einen gezielten neuen Start kannst du die Laufzeit neu starten und das Notebook erneut ausführen. Die Arbeit in der Werkstatt bleibt in ihrem eigenen Browser-Tab; Beobachtungen und Deutungen werden dort eingetragen.

## Module und Fragen

| Modul | Typische Untersuchung | Passender Forschungsweg |
|---|---|---|
| **Polarität und Löslichkeit** | Stoffpaare vergleichen; Molekülform und qualitative Bindungsdipole untersuchen | MW-002, MW-015 |
| **Isomerie** | Gleiche Summenformel, andere Verknüpfung oder räumliche Anordnung; Glucose-Lernweg | MW-001, MW-009, MW-012, MW-014, MW-013 |
| **Funktionelle Gruppen** | Gruppen in der Struktur erkennen und markieren; qualitative Reaktionsmöglichkeiten begründen | Ergänzende Themenaufgaben |
| **Konformere** | Räumliche Formen und relative Modellenergien vergleichen | MW-024 |
| **Wirkstoffe und Biomoleküle** | Funktionelle Gruppen, Stereochemie und mögliche Wechselwirkungen untersuchen | MW-027 |

[Alle neun Forschungswege mit Direktlinks](lernpfade.md)

## Strukturformel, 3D-Modell und Elementoberfläche

Die **2D-Struktur** zeigt Bindungsverknüpfungen, funktionelle Gruppen und eingezeichnete Stereochemie. Bei geeigneten Beispielen können Gruppen gezielt hervorgehoben werden. Das **3D-Modell** ergänzt die räumliche Anordnung: Drehe es so, dass die für deine Frage entscheidenden Gruppen sichtbar sind.

Die optionale **Elementoberfläche** färbt Bereiche nach den zugehörigen Elementen. Damit lassen sich beispielsweise sauerstoffhaltige Bereiche lokalisieren. Die Farben zeigen weder ein elektrostatisches Potential noch das Dipolmoment oder eine gemessene Polarität. Für eine Aussage über Wechselwirkungen brauchst du die Bindungen, funktionellen Gruppen und räumliche Anordnung.

## Modellwerte und experimentelle Daten auseinanderhalten

Bei kuratierten Vergleichen stehen Stoffdaten und chemische Erläuterungen in einer gemeinsamen Vergleichstabelle. Ergänzende RDKit-Modellwerte können aufgeklappt werden. Lies jeweils mit, **woher ein Wert stammt und unter welchen Bedingungen er gilt**.

| Anzeige | Bedeutung | Grenze |
|---|---|---|
| **Berechneter logP** | Modellwert für die Verteilung der betrachteten Stoffform zwischen Octanol und Wasser | Kein Messwert der Wasserlöslichkeit; bei ionisierbaren Stoffen ist das pH-abhängige Verhalten zusätzlich zu berücksichtigen. |
| **TPSA** | Aus Strukturfragmenten berechnete topologische polare Oberfläche | Keine im 3D-Fenster gemessene Oberfläche und kein Nachweis einer Proteinbindung. |
| **H-Brücken-Donoren/-Akzeptoren** | Regelbasierte Zählung geeigneter Strukturstellen | Beschreibt mögliche Kontakte; Geometrie, Protonierungszustand und Umgebung entscheiden über tatsächliche Kontakte. |
| **Experimentelle Stoffdaten** | Beispielsweise Siedetemperatur oder Löslichkeit aus den angegebenen Quellen | Stoffform, Temperatur, Druck und weitere Bedingungen beachten. |

Ein Vergleich wird aussagekräftig, wenn du diese Informationen zusammenführst. Ethanol und Dimethylether besitzen dieselbe Summenformel. Die unterschiedliche Möglichkeit, untereinander Wasserstoffbrücken auszubilden, hilft beim Deuten ihres unterschiedlichen Siedeverhaltens. Den Siedepunkt berechnet das 3D-Bild nicht.

## Molekülform und Dipole

Im Forschungsweg **MW-015** lassen sich CO₂, Wasser, Ammoniak und Methan untersuchen. Nach der Einzelanalyse führt **Bindungsdipole untersuchen** schrittweise von der Geometrie über Elektronegativitätswerte zu qualitativen Bindungsdipolen und ihrer Vektoraddition.

Die Pfeile sind ein anschauliches Modell. Ihre Länge ist nicht in Debye kalibriert. Die zusätzlich angebotenen experimentellen Referenzwerte werden getrennt betrachtet. Erkläre zunächst anhand der Symmetrie, warum sich die Beiträge bei CO₂ und Methan aufheben und bei Wasser und Ammoniak ein Gesamtdipol verbleibt.

## Isomerie und Glucose

Drei besondere Vergleiche ergänzen die Konstitutionsisomerie:

- **D-/L-Alanin:** Das stereogene Zentrum ist markiert. Untersuche den Unterschied zwischen Spiegelbild und gedrehter Ansicht. D/L, R/S und das Vorzeichen der optischen Drehung bezeichnen unterschiedliche Sachverhalte.
- **Maleinsäure/Fumarsäure:** Die räumliche Anordnung an der Doppelbindung wird mit Z/E beziehungsweise bei diesem Paar mit cis/trans beschrieben. Stoffdaten helfen zu prüfen, welche Folgen die unterschiedliche Anordnung hat.
- **Glucose:** Der eigene Ring–Ketten-Lernweg vergleicht die offene D-Glucose mit α- und β-D-Glucopyranose. Das anomere Zentrum entsteht bei der intramolekularen Halbacetalbildung. α und β sind Anomere, keine Konformere. Die Mutarotation liefert den experimentellen Bezug; die Modellansichten berechnen weder Gleichgewichtsanteile noch Reaktionsgeschwindigkeiten.

## Konformere: Minimasuche und gezielte Referenzen

Für die üblichen Konformerbeispiele werden verschiedene Startgeometrien erzeugt und im Kraftfeld minimiert. Die erhaltenen Modelle zeigen lokale Minima der verwendeten Rechnung.

**Cyclohexan bildet einen gezielten Sonderfall:** Das Lernlabor stellt Sessel, Twist-Boat, Wanne und Halbsessel gegenüber. Sessel und Twist-Boat sind Minima. Die Wanne ist eine Sattelgeometrie; der Halbsessel ist hier eine geometrisch eingeschränkte Referenz. Eine vollständige Übergangszustandssuche findet nicht statt. Relative MMFF-Potentialenergien sind keine experimentellen freien Energien oder bestimmten Ringinversionsbarrieren.

[Zur geführten Cyclohexan-Untersuchung](cyclohexan.md)

## Reaktivität und Wirkstoffe

Die Reaktivitätshinweise verbinden eine funktionelle Gruppe mit einer typischen Reaktionsmöglichkeit und einer chemischen Begründung. Sie beruhen auf hinterlegtem Fachwissen. Die App simuliert keine Reaktion und berechnet keinen allgemeinen Reaktivitätswert; Reaktionspartner und Bedingungen bleiben entscheidend.

Im Wirkstoffweg **MW-027** werden Ibuprofen, Acetazolamid, Acetylsalicylsäure und Atorvastatin als freie Molekülmodelle untersucht. Das kuratierte Ibuprofen ist **S-Ibuprofen in neutraler Säureform**. Diese Form darf nicht ungeprüft mit dem Protonierungszustand oder der Geometrie in einer Bindungstasche gleichgesetzt werden. Dass eine Gruppe einen Kontakt eingehen könnte, beweist noch keine tatsächliche Bindung.

## Eigene Erklärung und Ergebnissicherung

Die Lernkontrollen helfen, die eigene Vermutung zu prüfen. Formuliere zuerst eine Begründung, lies anschließend die Rückmeldung und verbessere bei Bedarf deine Erklärung. Ein sinnvolles Ergebnis nennt sowohl die Strukturbeobachtung als auch den dazu passenden Befund:

> „Ich erwarte …, weil … . Dafür spricht der Vergleich mit … . Offen bleibt … .“

Der vorbereitete Protokolltext des Lernlabors kann kopiert werden. Deine eigenen Beobachtungen, die überarbeitete Deutung und eine Modellgrenze hältst du im Forschungsprotokoll der Werkstatt fest. Dort kannst du das Ergebnis kopieren oder als Markdown-Datei exportieren.

**Quellen und Material:** [DIDACTIC-Dokumentation](https://github.com/ekerzendorfer/MOL_LAB_DIDACTIC/blob/main/README.md) mit den Referenzen zu Stoffdaten, Dipolen und Cyclohexan; [Forschungswege der Werkstatt](https://github.com/ekerzendorfer/MOLEKUELWERKSTATT/blob/main/data/learning_paths.json).
