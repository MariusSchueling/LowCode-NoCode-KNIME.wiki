# Ziel: Verarbeitung von *.pdf-Dateien
* Textinput einlesen
> Preprocessiong (z.B. Stoppwörter elimieren)

* Taggen von Metadaten
* Übertragen relevanter Daten: SQK-PB, Excel-Datei
* Intelligentes taggen

# Ablauf

## 1. Parsing
* Es gibt verschiedene Parser-Typen. Hier relevante: "PDF Parser" und "Tika Parser"

## 2. Tagging
* Anreicherung des Outputs mit Zusatzinformationen
* Analyse auf Termbasis (Kombination von Wörtern)
* Zuordnung Terme und Tag: z.B. Term: Stromverbrauch (Eigenname), Tag: NN (Nomen)

## 3. Transformation
* Überführung der Tabellenstruktur in "Bag of Words": 
>> [Bag Of Words Creator - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.transformation.bow.BagOfWordsNodeFactory2)
> Vorraussetzung für Preprocessiong

## 4. Preprocessing
* Vorverarbeitung (z.B. Filtern)
* Reduktion des Termsets
>> Filtern nach Wortart: 1. Verwendung vom [POS Tagger - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.tagging.pos.PosTaggerNodeFactory2) 2. Verwendung vom [Tag Filter - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.preprocessing.tagfilter2.TagFilterNodeFactory2)

## 5. Relevance
...

## 6. Transformation
...

# Umsetzung

* Benötigtes Element: [PDF Parser - Node](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest/org.knime.ext.textprocessing.nodes.source.parser.pdf.PDFDocumentParserNodeFactory) aus der Erweiterung: [KNIME Textprocessing](https://hub.knime.com/knime/extensions/org.knime.features.ext.textprocessing/latest)
* [PDF-Generierung](https://rechnungen-muster.de/rechnung-schreiben#rechnung-schreiben)
* [Vorlage für PDF-Daten-Extraktion](https://hub.knime.com/knime/spaces/Education/Courses/L4-DV%20Low%20Code%20Data%20Extraction%20and%20Visualization/Session_3/01_Exercises/03.2_Regex_with_PDFs_Exercise~EeOfxdbEFjAXC4zn/current-state)