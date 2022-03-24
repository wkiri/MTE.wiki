# Welcome to the MTE wiki!

The MTE system has three components:

1. The MTE database (stored as an [SQLite](https://www.sqlite.org/index.html) database following the [[MTE Database Schema]]
2. The MTE ingestion pipeline (which populates the database)
3. The MTE user interface (website) - used internally at JPL; not part of this repository

## Ingestion Pipeline
  * The pipeline takes in a PDF file and applies these steps
     * Convert PDF to text (using [Tika](https://tika.apache.org/))
     * Obtain document information such as title, authors, etc. (lookup via [ADS API](https://ui.adsabs.harvard.edu/help/api/) and fall back to extraction from the text content using [Grobid](https://github.com/kermitt2/grobid))
     * Extract (recognize) named entities, including Targets, Elements, Minerals, and Properties
        * Custom [CoreNLP NER](https://nlp.stanford.edu/software/CRF-NER.shtml) model
        * Custom [Python CRFSuite](https://python-crfsuite.readthedocs.io/en/latest/) model
     * Extract relations between entities (e.g., "contains") (using [jSRE](https://hlt-nlp.fbk.eu/technologies/jsre))
  * To generate an MTE database: see [detailed instructions](https://github.com/wkiri/MTE/blob/master/src/README.md)
  * [[MTE Wishlist]] - ideas for future improvements

## Web Interface
  * [[MTE Web Interface]] - including how to update it with changes

## Howto
  * [[Update CoreNLP NER]] and restart the CoreNLP server