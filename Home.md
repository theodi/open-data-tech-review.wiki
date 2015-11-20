There are a range of technologies that address different problems with creating, publishing and using open data. The aim of this project is to pull together information about these technologies, their advantages and disadvantages, to enable those who are performing these tasks to choose an appropriate technology, to avoid reinventing tools that already exist, and to identify tools to collaborate on.

This page is a list of open data tools. The current goal is for breadth rather than depth. Each tool should be linked to its home page, have a short description, a link to the organisation that has developed it, and a list of tags which could be extracted later.

As with Wikipedia, if something is missing add it so we all can know ;-)

## Cleaning / Transformation Tools

### Web Data Extraction Tools

 * [Apache Any23](http://any23.apache.org/): 'Anything To Triples' (any23) is a library, a web service and a command line tool that extracts structured data from Web documents. &mdash;  _From: [Apache](http://apache.org) - Tags: RDF, RDFa, Microdata, Microformats, CSV_
 * [Tableau Public](http://www.tableausoftware.com/public/): Imports from spreadsheets, databases etc; stores data in the cloud &mdash; _From: [Tableau Software](http://www.tableausoftware.com/) - Tags: spreadsheets, visualisation, Windows, cloud storage_
 * [URIBurner](http://uriburner.com/): service deliveriing RDF-based structured descriptions of Web-addressable resources (documents or real-world objects) in a variety of formats through Generic HTTP URIs. The underlying technology is [OpenLink Virtuoso Sponger](http://virtuoso.openlinksw.com/dataspace/dav/wiki/Main/VirtSponger), which takes an existing Web-accessible resource (webpage, media) and generates an RDF graph of its metadata using existing well-known ontologies as well as site-specific knowledge. URIBurner then re-presents this data either as a new HTML webpage, or directly as RDF in a variety of serializations (RDF/XML, text/n3, turtle, JSON). 
 * [Linked SDMX](https://github.com/csarven/linked-sdmx): SDMX-ML to RDF transformation. See also documentation: [Linked SDMX Data](http://csarven.ca/linked-sdmx-data)
 * [The DataTank](http://thedatatank.com/): see under Publication Tools below.
 * [Import.io](http://import.io): freemium app that proposes a user-friendly UI to extract tabular data from Web pages.
 * [Silk](http://silk-framework.com/): an open source framework for integrating heterogeneous data sources. 

### Enterprise API Data Extraction Tools

 * [Apache ManifoldCF](http://manifoldcf.apache.org/en_US/index.html): A framework for connecting source content repositories (like Microsoft Sharepoint and EMC Documentum) to target repositories (such as Apache Solr, OpenSearchServer or ElasticSearch). &mdash; _From: [Apache](http://apache.org) - Tags: API, indexing, cataloging, Enterprise_
 * [OpenLink Virtuoso and its Sponger](http://virtuoso.openlinksw.com/dataspace/dav/wiki/Main/VirtSponger): Virtuoso has built in features supporting RDB2RDF transformation (R2RML and Direct Mapping), including replication as well as fully dynamic RDF/Graph/Linked Data VIEWs of RDB data. Custom Sponger cartridges may be constructed for any relevant API.

### Excel/CSV/Tabular Data Extraction Tools

 * [Apache Any23](http://any23.apache.org/any23-plugins.html) &mdash; _see above, Web Data Extraction Tools_.
 * [cDatset] (http://ramblings.mcpher.com/Home/excelquirks/json): Anything jSon to Excel related, and library of Rest API/Excel integrations - Tags: jSon, Rest , Excel
 * [csv2rdf4lod automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki): (aka "csv2rdf4lod") csv2rdf4lod provides a quick and easy way to produce an RDF encoding of data available in CSV format. csv2rdf4lod also functions as a custom reasoner tailored for heavy-duty data integration. Although csv2rdf4lod can handle tabular data from well-structured RDBMS dumps, its forte is in handling "messier" tabular data created manually or using less rigorous information modeling strategies -- perfect for handling real data that evolved ''in the wild''. In either case, csv2rdf4lod is designed to aggregate and integrate multiple versions of multiple datasets of multiple source organizations in an incremental and backward-compatible way. Strong emphasis on provenance. - _From: [Tim Lebo](https://github.com/timrdf) @ [TWC RPI](http://tw.rpi.edu/) - Tags: csv, RDF, linked data, data quality, reconciliation, transformation, enhancement, provenance, linking, workflow_ 
 * [csv2xml](https://github.com/digital-preservation/csv-tools): An XSLT for converting CSV to XML; _From: [The National Archives](http://www.nationalarchives.gov.uk) - Tags: XML, CSV, TSV
 * [q](https://github.com/harelba/q): q allows performing SQL-like statements on tabular text data, including joins and subqueries; - Tags: CSV, TSV
 * [Google Refine](http://code.google.com/p/google-refine/) (note that this will become Open Refine, soon): Allows to clean up, transform, and link data in tabular form &mdash; _From: [Google](http://google.com) - Tags: cleaning, transformation, tabular data, linking, reconciliation, desktop tool_
 * [MessyTables](https://github.com/okfn/messytables): Python library to cope well opening the various variants of CSV and Excel files. It is used by OpenSpending amongst other OKF projects.
 * [OpenLink Virtuoso Sponger](http://virtuoso.openlinksw.com/dataspace/dav/wiki/Main/VirtSponger): Existing Cartridges support transformation from CSV and other tabular formats, among many other targets, to RDF. More cartridges are always under development.
 * [RDF Refine](http://refine.deri.ie/): Google Refine extension for exporting RDF &mdash; _From: [DERI](http://deri.ie) - Tags: RDF, linking, reconciliation, plug-in_
 * [ScraperWiki](https://scraperwiki.com/): Collaborative routine scraping of websites and Excel files to create an API &mdash; _From: [ScraperWiki](https://scraperwiki.com/) - Tags: HTML, CSV, Excel, API, scraping_
 * [Tabels](http://idi.fundacionctic.org/tabels/): Allows to clean up, transform, and link data, not only CSV, etc. but also  PC-Axis, ESRI shapefile, etc. &mdash; _From: [CTIC](http://www.fundacionctic.org/en) - Tags: cleaning, transformation, tabular data, linking, reconciliation, online tool_
 * [XLWrap](http://xlwrap.sourceforge.net/):  A spreadsheet-to-RDF wrapper, capable of transforming spreadsheets to arbitrary RDF graphs based on a mapping specification. It supports Microsoft Excel and OpenDocument spreadsheets such CSV/TSV files and it can load local files or download remote files via HTTP. &mdash; _From: [Andreas Langegger](http://www.langegger.at/) - Tags: RDF, Excel, CSV, TSV_
 * [Mr. Data Convertor](http://shancarter.com/data_converter/): Will convert your Excel data into one of several web-friendly formats, including HTML, JSON and XML. Tags: HTML, JSON, XML, Excel, MySQL, Ruby_
 * [Tarql](http://github.com/cygri/tarql): Small command-line tool for converting CSV to RDF, with a user-defined mapping expressed in standard SPARQL. _From: [Richard Cyganiak](http://richard.cyganiak.de/) - Tags: RDF, CSV, SPARQL_

## Storage

### Cloud Storage

 * [OpenStack Swift/S3](http://www.openstack.org/software/openstack-storage/): Open Source Cloud (IaaS) software using similar (interoperable) APIs as Amazon.  Multiple country based providers/companies that can assure provenance of data in the originating country (e.g. not subject to Patriot Act).
 * [Amazon S3](http://aws.amazon.com/s3/): Stores files for publication on the web; pricing based on amount stored and number of requests &mdash; _From: [Amazon](http://www.amazon.com/) - Tags: cloud, storage_
 * [Dropbox](https://www.dropbox.com/): Stores any files, which can then be made public on the web; paid-for option for organisations &mdash; _From: [Dropbox](https://www.dropbox.com/) - Tags: file storage, cloud_
 * [Google Drive](https://drive.google.com): Stores spreadsheets, which can be populated through forms you create, and can make them available on the web; used by Guardian Data Blog &mdash; _From: [Google](http://google.com) - Tags: spreadsheet, form, cloud_
 * [ScriptDB](https://developers.google.com/apps-script/scriptdb): Stores JSON data for use with Google Apps Script &mdash; _From: [Google](http://google.com) - Tags: JSON, cloud_

### JSON Storage
_Note what about key:value stores or rather see NoSQL wikipedia article?

 * [Apache CouchDB](http://couchdb.apache.org/): JSON database with replication, map/reduce &mdash; _From: [Apache CouchDB](http://couchdb.apache.org/) - Tags: json database, map/reduce, open source_
 * [Elasticsearch](http://elasticsearch.org/): JSON database with HTTP-based searching &mdash; _From: [Elasticsearch](http://elasticsearch.org/) - Tags: json database, search, open source_
 * [MongoDB](http://www.mongodb.org/): JSON database with replication, sharding, map/reduce and querying &mdash; _From: [MongoDB](http://www.mongodb.org/) - Tags: json database, map/reduce, open source_
 * [OpenLink Virtuoso](http://virtuoso.openlinksw.com/): Imports/digests JSON, and outputs same; native storage may be as RDB/SQL, RDF/Graph, JSON or other document/file, etc.

### XML Storage

 * [eXist](http://exist-db.org/): Native XML database and App platform; supports XQuery, XSLT, JSON, HTML. As well as XML, can also store and index binary documents - _Tags: xml database, xquery, xslt, json, open source_
 * [MarkLogic](http://www.marklogic.com/): XML database, can be used for storing binaries as well; supports XQuery, XSLT; can be configured to create web applications; 'Express' license for single developers &mdash; _From: [MarkLogic](http://www.marklogic.com/) - Tags: xml database, xquery, xslt, closed source_
 * [OpenLink Virtuoso](http://virtuoso.openlinksw.com/): [XML feature tutorials](http://demo.openlinksw.com/tutorial/xml/)

### Triplestores
_Note what about Graph stores like neo4j ?

_Note that Lars Marius Garshol has put together a very nice [comparison of RDF stores](http://www.garshol.priv.no/blog/231.html)._

 * [4store](http://4store.org/)
 * [5store](http://4store.org/trac/wiki/5store)
 * [Apache Jena](http://jena.apache.org/)
 * [BrightstarDB](http://brightstardb.com/)
 * [OpenLink Virtuoso](http://virtuoso.openlinksw.com/): [Guide to RDF/SPARQL features](http://docs.openlinksw.com/virtuoso/rdfsparql.html)
 * [OpenRDF Sesame](http://www.openrdf.org/)
 * [OWLIM](http://www.ontotext.com/owlim)
 * [Stardog](http://stardog.com/)
 * [Strabon](http://www.strabon.di.uoa.gr/)

### Retrieval and Loading ###

 * [GraphPusher](https://github.com/csarven/graphpusher)

## Semantic analysis

### OWL libraries

 * [Alibaba](http://www.openrdf.org/alibaba.jsp)
 * [Apache Jena](http://jena.apache.org/)
 * [OWLAPI](http://owlapi.sourceforge.net/)

### OWL reasoners

 * [Elk](https://github.com/klinovp/elk)
 * Fact++
 * [FuXi](http://code.google.com/p/fuxi/)
 * HermiT
 * JFact
 * [OpenLink Virtuoso](http://virtuoso.openlinksw.com/): [Guide to reasoning features](http://docs.openlinksw.com/virtuoso/rdfsparqlrule.html).
 * Pellet
 * RacerPro

## Publication Tools

 * [ckan](http://ckan.org/): For publishing, storing, and managing datasets.
 * [The DataTank](http://thedatatank.com/): Convert & publish data with APIs in CSV, XML, JSON, RDF.
 * [EVE](http://python-eve.org/) ([Github](https://github.com/nicolaiarocci/eve)): RESTful web API framework written in Python. Auto-generates API documentation. As of July 2013, supports XML and JSON data representations. Uses Flask and MongoDB. See also this [presentation](https://speakerdeck.com/nicola/developing-restful-web-apis-with-python-flask-and-mongodb).
 * [iQvoc](http://iqvoc.net): For creating SKOS(-XL) vocabularies (thesauri, taxonomies, classification schemes etc.)
 * [Linked Data Pages](https://github.com/csarven/linked-data-pages)
 * [LODSPeaKr](http://alangrafu.github.com/lodspeakr/) LODSPeaKr is a framework for quickly and easily creating Linked Data applications and for publishing RDF data. LODSPeaKr's SPARQL-based modelling approach lets you move quickly from SPARQL queries to published applications. Check out the [gallery of demo applications!](http://alangrafu.github.com/lodspeakr/applications.html) - _From: [Alvaro Graves](https://github.com/alangrafu) @ @ [TWC RPI](http://tw.rpi.edu/) - Tags: SPARQL, linked data, publishing_
 * [OpenLink Data Spaces (ODS)](http://ods.openlinksw.com/)
 * [URIBurner](http://uriburner.com/): service deliveriing RDF-based structured descriptions of Web-addressable resources (documents or real-world objects) in a variety of formats through Generic HTTP URIs. The underlying technology is Virtuoso's Sponger, which takes an existing Web-accessible resource (webpage, media) and generates an RDF graph of its metadata using existing well-known ontologies as well as site-specific knowledge. URIBurner then re-presents this data either as a new HTML webpage, or directly as RDF in a variety of serializations (RDF/XML, text/n3, turtle, JSON). 
 * [MyTardis](https://github.com/mytardis/mytardis): primarily used in the Academic sector for connecting to scientific instruments to store their data output, e.g. The Australia Syncrotron stores the data produced from its nine beam lines via MyTardis which then provides a GUI for scientists to share, license and publish their data for reference as part of their research.  Can be used with almost any scientific instrument that produces digital data, including microscopy, electron microscope, magnetic resonance imaging (fMRI, MRI), environmental sensors, marine sensors, etc.
 * [DataFlow](http://www.dataflow.ox.ac.uk/)
 * [GeoTriples](https://github.com/LinkedEOData/GeoTriples): Publishing geospatial data as Linked Open Geospatial Data
 * Callimachus
 * OASIS OData
 * Google Apps

### Linked Data API

 * [Elda](http://code.google.com/p/elda/)
 * [Pubby](https://github.com/cygri/pubby)
 * [Puelia](http://code.google.com/p/puelia-php/)
 * [QueryAll](https://github.com/queryall/queryall)
 * ...

## Analysis / Data Mining Tools 

* [R] (http://www.r-project.org/): focused on statistical analysis, but many packages available.
* [Weka] (http://www.cs.waikato.ac.nz/ml/weka/)

## Visualisation Tools

_See list in [Data Wrangling Handbook](http://schoolofdata.org/handbook/reference/visualization/)_

 * [ckan](http://ckan.org/): Has some visualisation, particularly around geolocation data.
     * Spreadsheet previewer and grapher - (http://okfnlabs.org/recline/)
     * WMS viewer using OpenLayers - (https://bitbucket.org/dread/ckanext-os)
 * [TileMill/Mapbox](http://mapbox.com/tilemill/): Interactive map builder.
 * d3js
  * [D3sparql](https://github.com/ktym/d3sparql): a Javascript library that uses D3js to transform SPARQL query results into cool visualizations.
 * Gephi
 * Google Visualisation Tools
 * [LODvis](http://lodvisualization.appspot.com/)
 * [OpenLink Data Explorer (ODE)](http://ode.openlinksw.com/)
 * [Pivot Viewer](http://www.openlinksw.com/dataspace/dav/wiki/Main/VirtTipsAndTricksGuide#Pivot%20Viewer%20and%20CXML)
 * Processing
 * [R] (http://www.r-project.org/)
      * [SPARQL for R](http://cran.r-project.org/web/packages/SPARQL/)
 * [Odyssey](https://cartodb.github.io/odyssey.js/): combining maps and storytelling
 * [CartoDB](https://cartodb.com/): maps from data
 * [Datawrapper](https://datawrapper.de/): outstanding open source tool for simple charts on the web.
 * [Sextant](http://sextant.di.uoa.gr/): a web-based and mobile ready platform
for visualizing, exploring and interacting with time-evolving linked geospatial data

## Development Frameworks

 * [CubicWeb](http://www.cubicweb.org) a semantic web framework written in Python to load, store, query, visualise and republish/share (open)data.