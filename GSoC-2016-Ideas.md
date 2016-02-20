Google Summer of Code 2016: Project Proposals
==========================

###Admins
* Org Admin -- Allister Beharry (allisterb)
* Org Admin -- Ken Duck

Introduction
-----------------

OSS Index uses Java code to index a wide range of security lists and feeds from NVD CVEs to security feeds for operating system distributions like Debian Linux and server applications like Drupal.

The data is extracted from the feeds and loaded into a SQL database. The REST API then responds to queries for this data by the different front-end applications like DevAudit. The front-end tools query the OSS Index API using a standard query format. The job of the back-end Java code is to do text-mining, parsing, and extraction of the relevant security information from disparate sources 

Proposed projects for Google Summer of Code 2016 include:

* Security feed data collectors
* Client front-ends

### Security feed data collectors

Security feed data collectors are written in Java. They read feeds and extract specific data of interest:

* Vulnerability title
* Date
* Description
* Applicable CVE(s) if known
* Product/package name

Data will be submitted to the database through a special-purpose API.

Security data feeds come in many forms. Some are RSS feeds, others are email lists, while others are HTML web pages that require scraping. Feeds may be in easy to parse forms like XML, while others are semi-formal text documents that require special parsing. HTML feeds are often a combination of the two.

Useful libraries that can assist with the project(s) include the following, however there is little restriction to the libraries actually used:

* org.jsoup » jsoup : [HTML parser](http://jsoup.org/)
* javax.xml.xpath : [XML document navigation](https://docs.oracle.com/javase/7/docs/api/javax/xml/xpath/package-summary.html)
* com.google.code.gson » gson : [JSON serialization/deserialization](https://github.com/google/gson)
* org.apache.httpcomponents » httpclient : [HTTP Client](https://hc.apache.org/httpcomponents-client-ga/)
* com.rometools » rome : [RSS and Atom Utilities](http://rometools.github.io/rome/)

### Client front-ends