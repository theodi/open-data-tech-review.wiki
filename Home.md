There are a range of technologies that address different problems with creating, publishing and using open data. The aim of this project is to pull together information about these technologies, their advantages and disadvantages, to enable those who are performing these tasks to choose an appropriate technology.

This page is a list of open data tools. Each tool should be linked to its home page, have a short description, a link to the organisation that has developed it, and a list of tags which could be extracted later.

## Cleaning / Transformation Tools

  * [Google Refine](http://code.google.com/p/google-refine/) (note that this will become Open Refine, soon): Allows to clean up, transform, and link data in tabular form &mdash; _From: [Google](http://google.com) - Tags: cleaning, transformation, tabular data, linking, reconciliation, desktop tool_
  * [RDF Refine](http://refine.deri.ie/): Google Refine extension for exporting RDF &mdash; _From: [DERI](http://deri.ie) - Tags: RDF, linking, reconciliation, plug-in_
  * [Tabels](http://idi.fundacionctic.org/tabels/): Allows to clean up, transform, and link data, not only CSV, etc. but also  PC-Axis, ESRI shapefile, etc. &mdash; _From: [CTIC](http://www.fundacionctic.org/en) - Tags: cleaning, transformation, tabular data, linking, reconciliation, online tool_
  * [Tableau Public](http://www.tableausoftware.com/public/): Imports from spreadsheets, databases etc; stores data in the cloud &mdash; _From: [Tableau Software](http://www.tableausoftware.com/) - Tags: spreadsheets, visualisation, Windows, cloud storage_
  * [csv2rdf4lod automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki): (aka "csv2rdf4lod") csv2rdf4lod provides a quick and easy way to produce an RDF encoding of data available in CSV format. csv2rdf4lod also functions as a custom reasoner tailored for heavy-duty data integration. Although csv2rdf4lod can handle tabular data from well-structured RDBMS dumps, its forte is in handling "messier" tabular data created manually or using less rigorous information modeling strategies -- perfect for handling real data that evolved ''in the wild''. In either case, csv2rdf4lod is designed to aggregate and integrate multiple versions of multiple datasets of multiple source organizations in an incremental and backward-compatible way. Strong emphasis on provenance. - _From: [Tim Lebo](https://github.com/timrdf) @ [TWC RPI](http://tw.rpi.edu/) - Tags: csv, RDF, linked data, data quality, reconciliation, transformation, enhancement, provenance, linking, workflow_ 

### Web Data Extraction Tools

 * [Apache Any23](http://any23.apache.org/): 'Anything To Triples' (any23) is a library, a web service and a command line tool that extracts structured data from Web documents. &mdash;  _From: [Apache](http://apache.org) - Tags: RDF, RDFa, Microdata, Microformats, CSV_

### Enterprise API Data Extraction Tools

 * [Apache ManifoldCF](http://manifoldcf.apache.org/en_US/index.html): A framework for connecting source content repositories (like Microsoft Sharepoint and EMC Documentum) to target repositories (such as Apache Solr, OpenSearchServer or ElasticSearch). &mdash; _From: [Apache](http://apache.org) - Tags: API, indexing, cataloging, Enterprise_

### Excel/CSV Data Extraction Tools

  * [XLWrap](http://xlwrap.sourceforge.net/):  A spreadsheet-to-RDF wrapper, capable of transforming spreadsheets to arbitrary RDF graphs based on a mapping specification. It supports Microsoft Excel and OpenDocument spreadsheets such CSV/TSV files and it can load local files or download remote files via HTTP. &mdash; _From: [Andreas Langegger](http://www.langegger.at/) - Tags: RDF, Excel, CSV, TSV_
  * [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation): A quick and easy way to produce RDF from CSV &mdash; _From: [Tim Lebo](http://tw.rpi.edu/web/person/TimLebo) at RPI - Tags: RDF, CSV, TSV_
  * [csv2xml](https://github.com/digital-preservation/csv-tools): An XSLT for converting CSV to XML; _From: [The National Archives](http://www.nationalarchives.gov.uk) - Tags: XML, CSV, TSV
  * [Apache Any23](http://any23.apache.org/any23-plugins.html) &mdash; _see above, Web Data Extraction Tools_.
  * [ScraperWiki](https://scraperwiki.com/): Collaborative routine scraping of websites and Excel files to create an API &mdash; _From: [ScraperWiki](https://scraperwiki.com/) - Tags: HTML, CSV, Excel, API, scraping_
  * [cDatset] (http://ramblings.mcpher.com/Home/excelquirks/json): Anything jSon to Excel related, and library of Rest API/Excel integrations - Tags: jSon, Rest , Excel

## Storage

### Cloud Storage

  * [Amazon S3](http://aws.amazon.com/s3/): Stores files for publication on the web; pricing based on amount stored and number of requests &mdash; _From: [Amazon](http://www.amazon.com/) - Tags: cloud, storage_
  * [Google Drive](https://drive.google.com): Stores spreadsheets, which can be populated through forms you create, and can make them available on the web; used by Guardian Data Blog &mdash; _From: [Google](http://google.com) - Tags: spreadsheet, form, cloud_
  * [ScriptDB](https://developers.google.com/apps-script/scriptdb): Stores JSON data for use with Google Apps Script &mdash; _From: [Google](http://google.com) - Tags: JSON, cloud_
  * [Dropbox](https://www.dropbox.com/): Stores any files, which can then be made public on the web; paid-for option for organisations &mdash; _From: [Dropbox](https://www.dropbox.com/) - Tags: file storage, cloud_

### JSON Storage

  * [MongoDB](http://www.mongodb.org/): JSON database with replication, sharding, map/reduce and querying &mdash; _From: [MongoDB](http://www.mongodb.org/) - Tags: json database, map/reduce, open source_
  * [Apache CouchDB](http://couchdb.apache.org/): JSON database with replication, map/reduce &mdash; _From: [Apache CouchDB](http://couchdb.apache.org/) - Tags: json database, map/reduce, open source_
  * [Elasticsearch](http://elasticsearch.org/): JSON database with HTTP-based searching &mdash; _From: [Elasticsearch](http://elasticsearch.org/) - Tags: json database, search, open source_

### XML Storage

  * [eXist](http://exist-db.org/): Native XML database and App platform; supports XQuery, XSLT, JSON, HTML. As well as XML, can also store and index binary documents - _Tags: xml database, xquery, xslt, json, open source_
  * [MarkLogic](http://www.marklogic.com/): XML database, can be used for storing binaries as well; supports XQuery, XSLT; can be configured to create web applications; 'Express' license for single developers &mdash; _From: [MarkLogic](http://www.marklogic.com/) - Tags: xml database, xquery, xslt, closed source_

### Triplestores

_Note that Lars Marius Garshol has put together a very nice [comparison of RDF stores](http://www.garshol.priv.no/blog/231.html)._

  * [4store](http://4store.org/)
  * [5store](http://4store.org/trac/wiki/5store)
  * [Apache Jena](http://jena.apache.org/)
  * [BrightstarDB](http://brightstardb.com/)
  * [OpenRDF Sesame](http://www.openrdf.org/)
  * [OWLIM](http://www.ontotext.com/owlim)
  * [Stardog](http://stardog.com/)
  * [Virtuoso](http://virtuoso.openlinksw.com/)

### Retrieval and Loading ###

  * [GraphPusher](https://github.com/csarven/graphpusher)

## Semantic analysis

### OWL libraries

  * [OWLAPI](http://owlapi.sourceforge.net/)
  * [Apache Jena](http://jena.apache.org/)
  * [Alibaba](http://www.openrdf.org/alibaba.jsp)

### OWL reasoners

  * Pellet
  * HermiT
  * RacerPro
  * Fact++
  * JFact
  * [Elk](https://github.com/klinovp/elk)

## Publication Tools

  * Google Apps
  * OASIS OData
  * Callimachus
  * [Linked Data Pages](https://github.com/csarven/linked-data-pages)
  * [ckan](http://ckan.org/): For publishing, storing, and managing datasets.
  * [LODSPeaKr](http://alangrafu.github.com/lodspeakr/) LODSPeaKr is a framework for quickly and easily creating Linked Data applications and for publishing RDF data. LODSPeaKr's SPARQL-based modelling approach lets you move quickly from SPARQL queries to published applications. Check out the [gallery of demo applications!](http://alangrafu.github.com/lodspeakr/applications.html) - _From: [Alvaro Graves](https://github.com/alangrafu) @ @ [TWC RPI](http://tw.rpi.edu/) - Tags: SPARQL, linked data, publishing_

### Linked Data API

  * Puelia
  * [Elda](http://code.google.com/p/elda/)
  * [QueryAll](https://github.com/queryall/queryall)
  * [Pubby](https://github.com/cygri/pubby)
  * ...

## Visualisation Tools

_See list in [Data Wrangling Handbook](http://handbook.schoolofdata.org/en/latest/reference/visualization.html)_

  * Google Visualisation Tools
  * R
  * d3js
  * Processing
  * Gephi
  * [LODvis](http://lodvisualization.appspot.com/)
  * [ckan](http://ckan.org/): Has some visualisation, particularly around geolocation data.