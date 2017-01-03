Welcome to the org.fiware.qa.documentation.measurements wiki!

This software module performs data analysis of scraped web pages of the [FIWARE Catalogue](https://catalogue.fiware.org/) to assess their compliance with the [Compliance Guide](https://forge.fiware.org/plugins/mediawiki/wiki/fiware/index.php/Working_with_the_FIWARE_catalogue#Guidelines_on_what_to_write).

# Information across component lifecycle

## Development environment

### Prerequisites
* Ubuntu, for Java coding Windows as well
* Eclipse IDE
* JDK 1.8

### Run in a development environment
* Checkout this repository
* Navigate to the class org.fiware.qa.documentation.measurements.Runner and execute it via Eclipse IDE

## Deploy dockerized microservice
* run build.sh, this should build a Docker image and start the service container (default port 9009)
* validate service: run smoketest.sh


# Software architecture considerations

Currently, this software module uses the local text file items.json as input. However, the module has Jersey packaging and needs to have a REST interface to exchange data. Currently, we work on the core measurment logic. This module is also thought to be a template for measurements of other types.

RESTful API (in work)
* (internal) Update internal data representation from the scraper service GET scraper.url/enablers (will get you what you currently find in the items.json)
* GET logfile/<ENABLER-NAME> gets logfile for latest measurment (TXT)
* GET scoring/<ENABLER-NAME> gets labeling score matrix with labels (CSV) as displayed here
https://github.com/sigspl/org.fiware.qa.documentation.measurements/blob/master/enablers_data.csv
* GET label/<ENABLER-NAME> gets just the label token for a given Enabler e.g. "A+++"



