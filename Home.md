Welcome to the org.fiware.qa.documentation.measurements wiki!

This software module performs data analysis of scraped web pages of the [FIWARE Catalogue](https://catalogue.fiware.org/) to assess their compliance with the [Compliance Guide](https://forge.fiware.org/plugins/mediawiki/wiki/fiware/index.php/Working_with_the_FIWARE_catalogue#Guidelines_on_what_to_write).


# Development environment
* Ubuntu, for Java coding Windows as well
* Eclipse IDE
* JDK 1.8


# Run in a development environment
* Checkout this repository
* Navigate to the class org.fiware.qa.documentation.measurements.Runner and execute it via Eclipse IDE

# Software architecture considerations

Currently, this software module uses the local text file items.json as input. However, the module has Jersey packaging and needs to have a REST interface to exchange data. Currently, we work on the core measurment logic. This module is also thought to be a template for measurements of other types.



