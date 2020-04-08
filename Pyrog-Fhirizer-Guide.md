# Pyrog Fhirizer Guide
_This guide is under construction._

This guide explains how to use pyrog to transform medical data into interoperable FHIR data

## Create a new source

The first step when you start mapping is to create a new source in pyrog. To do so, some data are required :

* The template name
* The source name
* The json database scheme
* (optional) An existing mapping


## Connect the new source to a database 

To connect to a database, the parameters required are :

* The host ip
* The port
* The database name
* The login
* The password


## Add a new resource

### Preview source table

### Preview target FHIR Resource


# What is a Primary Key? 
A primary key helps the ETL process the table row by row. It is the primary key of the source table we are transforming. It is specified in the three dots (...) next to the name of the resource you are working on, in the left-handside. 