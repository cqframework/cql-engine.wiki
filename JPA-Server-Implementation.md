# JPA Server Implementation

## Motivation
CQL execution can rely unnecessarily on the use of HTTP requests to retrieve model-specific resources. For example, the execution of CQL libraries using the FHIR model requires the existence of a [FHIR resource provider](http://hapifhir.io/doc_rest_server.html#Defining_Resource_Providers) and a [FHIR terminology provider](http://build.fhir.org/terminology-service.html). The resource provider contains the [FHIR resources](http://build.fhir.org/resourcelist.html) and the terminology provider contains the [valuesets](http://build.fhir.org/valueset.html) and [codesystems](http://build.fhir.org/codesystem.html) necessary to execute the library. Generally being implemented as a [RESTFul](https://en.wikipedia.org/wiki/Representational_state_transfer) web service, the resource provider and terminology provider information is accessed through HTTP requests, which are slow and expensive. Additionally, depending on an external service introduces security and performance issues that come with sending data over a network. 

## HAPI JPA Server
HAPI provides a [JPA server](http://hapifhir.io/doc_jpa.html) module that makes use of an embedded database to store FHIR resources along with the [Java Persistence API](https://en.wikipedia.org/wiki/Java_Persistence_API) to manage the database. The data within the embedded database is manipulated with the use of a [Data Access Object](https://en.wikipedia.org/wiki/Data_access_object) (DAO). The DAO maintains direct access to the database's data access layer without exposing the details of the database, which is fast and secure. 

### Example Implementations
 - [CQL Measure Processor](https://github.com/DBCG/cql_measure_processor)
 - [HAPI JPA Example](https://github.com/jamesagnew/hapi-fhir/tree/master/hapi-fhir-jpaserver-example)
