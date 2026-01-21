# Policy → Ontology Class Finder (Very Basic Web App)

This tiny Flask app lets you:
- Search for a **Manufacturer** individual from your ontology
- View the **privacy policy** text stored as a data property on that individual
- See **suggested ontology classes** that fit the policy text (simple keyword+cosine baseline)
- Show which **laws** apply to those classes based on **class annotations**

## 1) Install
```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1  (if execution policy blocks, use: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned)
source .venv/bin/activate  # Windows CMD: .venv\Scripts\activate.bat
pip install -r requirements.txt
```

## 2) Configure
Edit `config.json`:
- `ontology_path`: path to your .owl/.ttl/.rdf file, e.g., `data/owl/privacy.owl`
- `manufacturer_class_iri`: IRI of your Manufacturer class
- `policy_property_iri`: IRI of the data property that holds the privacy policy text
- `law_annotation_predicates`: predicates your classes use to point at applicable laws (e.g., `...#appliesLaw`)
- `law_matchers`: keywords used to map annotation values to the four laws (tweak for your ontology labels)

## 3) Run
```bash
python app.py
```
Open http://127.0.0.1:5000 and search for a manufacturer (e.g., Apple, AXS, Billboard).

### How laws are detected
For each suggested class, the app scans the configured `law_annotation_predicates` and matches the object (URI or literal)
against `law_matchers`. Adjust keywords to fit your annotations.

> NOTE: This is a transparent baseline for your assignment—easy to read and explain. You can swap to TF‑IDF/embeddings later.
