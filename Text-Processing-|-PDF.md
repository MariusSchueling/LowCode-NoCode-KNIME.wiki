# Ziel: Verarbeitung von *.pdf-Dateien
* Textinput einlesen: Preprocessiong (z.B. Stoppwörter elimieren)

* Intelligentes Taggen von Metadaten
* Übertragen relevanter Daten: SQK-PB, Excel-Datei

# Ablauf

## 1. Parsing
* Es gibt verschiedene Parser-Typen. Hier relevante: [PDF Parser - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.pdf.PDFDocumentParserNodeFactory) und [Tika Parser - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.tika.TikaParserNodeFactory)

## 2. Tagging
* Anreicherung des Outputs mit Zusatzinformationen
* Analyse auf Termbasis (Kombination von Wörtern)
* Zuordnung Terme und Tag: z.B. Term: Stromverbrauch (Eigenname), Tag: NN (Nomen)

## 3. Transformation
* Überführung der Tabellenstruktur in "Bag of Words": [Bag Of Words Creator - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.transformation.bow.BagOfWordsNodeFactory2): Vorraussetzung für Preprocessing

## 4. Preprocessing
* Vorverarbeitung (z.B. Filtern)
* Reduktion des Termsets: 
* Filtern nach Wortart: 1. Verwendung vom [POS Tagger - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.tagging.pos.PosTaggerNodeFactory2) 
* 2. Verwendung vom [Tag Filter - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.preprocessing.tagfilter2.TagFilterNodeFactory2)

## 5. Relevance
...

## 6. Transformation
...

# Umsetzung
* Datenquelle erstellen: [PDF-Rechnung-Generierung](https://rechnungen-muster.de/rechnung-schreiben#rechnung-schreiben)
## Automatisierte Daten-Extraktion
* 1. Variante mit [PDF Parser - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.pdf.PDFDocumentParserNodeFactory) aus der Erweiterung: [KNIME Textprocessing](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest) // Extraktion aus einem einzelnen PDF
* 2. Variante mit [Tika Parser - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.tika.TikaParserNodeFactory) // Extraktion aus mehreren PDFs mittels Chunk Loop
* [Workflow-Vorlage für PDF-Daten-Extraktion (02_Regex_with_PDFs_Exercise)](https://hub.knime.com/knime/spaces/Education/Courses/L4-DV%20Low%20Code%20Data%20Extraction%20and%20Visualization/Session_3/01_Exercises/03.2_Regex_with_PDFs_Exercise~EeOfxdbEFjAXC4zn/current-state)
### Konkrete Anwendung der Workflow-Vorlage:
* Oben: 1. Variante mit PDF Parser
* Unten: 2. Variante mit Tika Parser
![Screenshot: konkrete Anwendung der Workflow-Vorlage](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/ae965478-1c13-4ddd-ab27-db454d1f1b6c)
## Automatisierte Daten-Extraktion aus einer CSV-Datei

## 21.11.23
Festgestelltes Problem: Die verwendete Parser Nodes wurden nur mit englischen Sprachmodellen trainiert und funktionieren daher nicht akkurat mit Dokumenten in deutscher Sprache.

### Screenshot: Umsetzung in KNIME
![Screenshot: Umsetzung in KNIME](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/5b14329d-fda5-48c2-aa0b-60a7b06d7e8b)

## PDF-Daten-Extraktion von einzelnen Metadaten
* Nutzungen von Tagging/ Therme
* RegEx-Filterung
### Screenshot: Umsetzung in KNIME - Work in Progress
![Screenshot: Umsetzung in KNIME](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/23332207-4adf-4e71-b20d-e95e69e650fe)

## 28.11.23:
* Optimierung, die aus der Erkenntnis vom 21.11.23 resultiert: Import vom [KNIME Textprocessing German Language Pack](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing.language.german/latest). Dieses Modul enthält Modelle zur Verarbeitung natürlicher Sprache **für Deutsch**. Damit kann der Text akkurater verarbeitet werden aufgrund der Optimierung der Texterkennung für deutsche Texte.

* Integration vom [Table Creator](https://hub.knime.com/knime/extensions/org.knime.features.base/latest/org.knime.base.node.io.tablecreator.TableCreator2NodeFactory) um ein Wörterbuch zu realisieren. Mittels RegEx oder der einfachen Angabe von konkreten Wörtern kann nachher eine Filterung nach diesen stattfinden.

* Integration vom [Wildcard Tagger](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.tagging.dict.wildcard.WildcardTaggerNodeFactory2). Dieser Node markiert Begriffe, die mit den in einer Zeichenfolgenspalte angegebenen Platzhalter- oder regulären Ausdrücken (RegEx) übereinstimmen, und weist einen angegebenen Tag-Wert und -Typ zu. 

* Integration des [Term Neighborhood Extractor](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.transformation.termneighborhoodextractor.TermNeighborhoodExtractorNodeFactory), um den Kontext von Termen zu erfassen, indem man die Nachbarn von dem Term rechts und links erfasst und so bspw. den ausstehenden Zahlbetrag aus einer Rechnung zu extrahieren. (Siehe Screenshot)

### Screenshot: Umsetzung in KNIME - Work in Progress
![Screenshot: Umsetzung in KNIME - Work in Progress](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/b467f7c4-5759-4492-8e89-8ed0c8bbb780)

## 05.12.23:
* Workflow auf der Basis von OCR für bildbasierte PDFs erstellt.
* Umsetzung mithilfe vom [Tika Parser](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.tika.TikaParserNodeFactory) , [Image Reader (Table)](https://hub.knime.com/knime/spaces/Examples/99_Community/01_Image_Processing/01_Tutorials/01_Node_Tutorials/01_Image_Reader/02_Image_Reader_Table~1WYhEwinaz9Wyqqs/current-state), [Tess4J](https://hub.knime.com/bioml-konstanz/extensions/org.knime.knip.tess4j.feature/latest/org.knime.knip.tess4j.base.node.Tess4JNodeFactory), [Image Normalizer](https://hub.knime.com/bioml-konstanz/extensions/org.knime.knip.feature/latest/org.knime.knip.base.nodes.proc.ImgNormalizerNodeFactory)

### Screenshot: Umsetzung in KNIME
![Screenshot 2023-12-11 175932](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/07792b4b-c4d4-4c2d-851f-221971ea067c)


## 03.01.24:
* Sparleck bekommt die Stromrechnungen neuerdings per PDF-Datei vom Lieferanten direkt und scannt sie nicht mehr ein.
Hintergrund war, dass es in "KNIME" Probleme mit den gescannten (bildbasierten) PDF-Dateien gab. Mit den angehängten textbasierten PDFs sollte die Kompatibilität deutlich besser sein. Daher werde ich nun mit den neuen PDF-Datei einen Workflow erstellen:
* RegEx: Erstellung & Testen von RegEx-Filtern unter https://regex101.com/

### Screenshot: Umsetzung in KNIME
![image](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/bec068ef-6679-47a6-988b-6beb9ab97569)

## Finale Version
![Screenshot 2024-01-22 152846](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/6a498c30-82dd-466c-8885-b4d5343179e6)
![Screenshot 2024-01-22 110638](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/30ddf222-6bad-4c4b-ae14-6d7099ee3b97)
![Screenshot 2024-01-22 111525](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/c623a00a-150c-4738-873d-12fbb7f3687c)
![Screenshot 2024-01-22 110506](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/d0d62d63-dbb3-4f05-9268-379fc1ef7029)
![Screenshot 2024-01-22 111929](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/8ef6acf3-4beb-4b3c-b9fb-93c3e845e95e)
![Screenshot 2024-01-22 110947](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/bc8c1c1c-1e69-4495-8cce-f19d3d9c6354)
![Screenshot 2024-01-22 150748](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/456b0995-eaef-4e7e-a3f9-7c97a579f6ae)
![Screenshot 2024-01-22 152014](https://github.com/MariusSchueling/LowCode-NoCode-KNIME/assets/103413201/6d7423ca-58c4-4099-9a89-ff2a14b79015)

**Für eine detaillierte Erklärung der einzelnen Konten sei an dieser Stelle an meiner Ausarbeitung verwiesen.**
