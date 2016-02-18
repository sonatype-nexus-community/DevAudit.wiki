###Ideas page for Google Summer of Code 2016

The biggest need we have right now is the back-end extraction of software vulnerabilities from the various security feeds. OSS Index uses Java code to index a wide range of security lists and feeds from NVD CVEs to security feeds for operating system distributions like Debian and server applications like Drupal.

The data is extracted from the feeds and loaded into a SQL database. The REST API then responds to queries for this data by the different front-end applications like DevAudit. The front-end tools query the OSS Index API using a standard query format. The job of the back-end Java code is to do text-mining, parsing, and extraction of the relevant security information from disparate sources 


####Admins
Org Admin -- Allister Beharry (allisterb)
Org Admin -- Ken Duck