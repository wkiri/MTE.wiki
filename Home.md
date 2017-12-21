# Welcome to the MTE wiki!

The MTE system has three components:

1. The MTE database (indexed using [Solr](http://lucene.apache.org/solr/))
2. The MTE ingestion pipeline (which populates the DB)
3. The MTE user interface 

## Ingestion Pipeline
  * The pipeline takes in a PDF file and applies these steps
     * Convert PDF to text (using [Tika](https://tika.apache.org/))
     * Extract document information such as title, authors, etc. (using [Grobid](https://github.com/kermitt2/grobid))
     * Remove references (using a custom regular expression)
     * Extract (recognize) named entities, including Targets, Elements, and Minerals
        * Custom [CoreNLP NER](https://nlp.stanford.edu/software/CRF-NER.shtml) model
        * Custom [Python CRFSuite](https://python-crfsuite.readthedocs.io/en/latest/) model
     * Extract relations between entities (e.g., "contains") (using [jSRE](https://hlt-nlp.fbk.eu/technologies/jsre))
  * [[Parser Indexer Pipeline]] - installation, setup, and maintenance

## Web Interface
  * [[MTE Web Interface]] - including how to update it with changes

## Howto
  * [Setup fresh Solr index](Creating-Solr-Index-from-Scratch)
  * [[Add new documents to Solr index]]
  * [[Update CoreNLP NER]] and restart the CoreNLP server