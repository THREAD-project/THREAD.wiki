## Basic Structure

The end goal of THREAD is to facilitate and support an ecosystem of independent software modules, each of which performs a specific task. Each module can be used independently, with the ability to import and export XML that conforms to the TEI standard. Each module will also be accessible through a web services API based on an extension of the Distributed Text Services standard. This will allowing the various modules to work together as a single software suite. In some cases, a module will simply be a “wrapper” or around existing tools, allowing them to talk to one another efficiently.

Using web APIs and URL parameters for inter-module communication will mean, among other things, that an instance of a module running on one project’s server could be made available for seamless use by other projects as well. It also means that each module can be written using whatever languages or technologies the developers like. User interfaces will be developed separately from the “back-end” modules, so that they can be easily customized and updated.

## Tasks to Be Supported

The modules will be designed around a standard workflow following the stages listed below. Any given project will not necessarily use many of these functions, but the goal is to provide a unified workflow that encompasses the whole range of tasks involved in producing, publishing, and analyzing ancient texts. Beside each function is a list of projects of which we are aware that already implement that function. If you know of additional projects implementing any of this (or related) functionality, please let us know.

| Task | Existing Tools and/or Standards |
|----- | ------------------------------- |
| Curating and navigating a catalog of works* | VMRCRE, TC, CITE, MyCapitains, CTS, DTS, PerseusDL, LDAB, Pinakes, Papyri.info, DLL, Perseus Catalog, Archive.org, LACE, Medium, TEItoCEX, Nemo, Nautilus, GoCITE, Nomenklatura |
| Curating and navigating a catalog of witnesses* | Papyri.info, VMRCRE, DLL, Zotero, IIIF, IIIF.ArchiveLab.org, CLTK, PN, DDDP, Pinakes, vHMML, Bodleian |
| Curating and navigating a collection of witness* images | Papyri.info, VMRCRE, DLL, Zotero, IIIF, IIIF.ArchiveLab.org, CLTK, PN, DDDP, Pinakes, vHMML, Bodleian |
| Creating witness image reference range metadata | VMRCRE |
| Automated transcription of witnesses* (conversion, OCR) | Transkribus, HEML/LACE/Rigaudon, dhSegment, CRNN, In Codice Ratio, Enigma, Transcoder, EFES, LatinOCR.org, ancientgreekocr.org, CLTK, TLGU, OxGarage, Docx2TEI |
| Human Transcription of witnesses* (crowdsourcing, curating, reconciling) | WFCE-OTE (VMRCRE), T-PEN, Brucheion, PE, Tikkoun Sofrim, CoPHIProofreader, Optical Character Recognition for Coptic |
| Normalization of transcriptions | CLTK, VMRCRE, Correcteur orthographique latin, Coptic Normalizer |
| Alignment of image region to transcribed text | TILE, TEICAT, image_markup, CodexSinaiticus |
| Collation of transcriptions (automated, curating, adding variants) | CollateX, Juxta, VISCOLL, TEICAT, WFCE-OTE(VMRCRE) |
| Grammatical tagging (automatic, editing) | Morpheus2 (Archimedes), SALT, CLTK, Coptic Tokenizer, Collatinus, Morphadorner, ANNIS, Coptic Scriptorium, Arethusa, Sematia, LatMor, TreeTagger, LatinOWL, LatLem, Schinke |
| Syntactical tagging | Perseids, CLTK, Arethusa, Alpheios, Universal Dependencies, Ancient Greek and Latin Dependency Treebank, INESS |
| Semantic tagging | BabelNet, CLTK, Ontolex |
| Translation (Automated glossing, editing, reordering, aligning) | Logeion, Translatum LSJ, Alpheios Translation Alignment Editor, mkAlign, Ugarit, TAN |
| Annotation (adding, viewing) | Perseids, CATMA, Recogito 2, DM(digitalmappa), eLaborate, Archetype |
| Searching of texts | Philologic, Corpkit, Ereuna, EMDROS |
| Textual analysis | CLTK, Tesserae CASET, Versioning Machine |
| Exporting of images | IIIF |
| Presenting reader-friendly texts (screen, print) | TEI Publisher, CETEIcean, EpiDoc stylesheets, AppCrit, CLTK, EFES, EVT, Archetype, Edition Production Technology, XTF, Web Application for Computational Philology, TEI Critical Apparatus Toolbox, XeTeX, Overleaf, epub-tools |
| Data storage (storage, versioning, backup) | digilib, DataTank, CONTENTdm, DSpace |

\* [Note: By “Work” we mean a composition such as 1 Enoch, which may be written in various “Text”s (e.g., the Ethiopic version of 1 Enoch, the Aramaic version), and preserved in various documents (manuscripts, inscriptions, printed editions) as “Witness”es to the Text.]