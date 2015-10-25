# Overview

Bloglr is a very small sample blog application built around the Java EE platform that runs on the Glassfish Application Server. MySQL datasource is used as the backend storage persistence.

## Technology Stack

* JSF
* CDI
* JTA
* EJB
* JPA

## Architecture

A multi-tiered web application where JSF is the primary focused. As JSF is a component-oriented based web application framework by nature, this whole application follows a Component Based Architecture. 

![Architecture Diagram](https://raw.githubusercontent.com/colinbut/bloglr/master/doc/architecture.png)

### Web Tier

JSF (Java Server Faces) is used at the presentation layer. Views are implemented using classic HTML and CSS. Data to be presented are represented in the Viewmodel where DTO (Data Transfer Objects) are used. 

### Business Tier

Model:

CDI (Context & Dependency Injection) is used for implementing application business logic using Managed Beans and Dependency Injection techniques. 

EJB (Enterprise JavaBeans) is further used to provide an extra layer of abstraction between the BO (Business Objects) and the PO (Persistence Objects). 

It is not recommended to be mixing CDI with EJB since CDI is the way forward which many believe plus EJB is heading to be obsolete. Although, this is still subject to much debate in the Java EE community. 

Transactions:

JTA (Java Transaction API) is also used in the BO to demarcate transactions. EJBs are transactional by nature however. 

### Persistence Tier 

JPA (Java Persistence API) is used for the Object-Relational mapping between the RDBMS and the Application domain model entity objects. Hibernate is used as the JPA implementation.


### Domain Model

A hybrid Model-Entity domain is used. The choice for this was mainly to provide separation of concerns thus decoupling each component from others since each of them will be running in each individual physical server when the application is scaled up. This means there is a requirement for the transformation between the different variations of the model objects in each object graph.

### Caching

TBD - A cache mechanism will be used in future. 