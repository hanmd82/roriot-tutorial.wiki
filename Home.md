# RoR IoT Tutorial Wiki

A Ruby on Rails tutorial for Internet-of-Things server applications.

This tutorial describes a walkthrough of a simple Web application server for Internet-of-Things and/or Sensor Network applications, based on [Ruby on Rails](http://rubyonrails.org/) and hosted in the cloud. Specifically the RoR web application exposes a REST data API for the persistence and manipulation of data, as well as subsequent querying and retrieval for visualization and analysis.

The target audience of this intermediate-level tutorial are software developers and engineers with some experience in developing MVC web applications. This tutorial also covers some best practices in software design, development and deployment.

**NOTE:** There are many other [backend-as-a-service offerings](http://www.programmableweb.com/news/50-backend-apis-cloudmine-mydigitalstructure-and-quickblox/2012/10/17) such as [FireBase](https://www.firebase.com/) (recommended), that can provide a server back-end service to persist and query data. For the software developer interested to learn how to develop such a data service from scratch, this tutorial serves as a technical guide through the design, development and deployment of a web application server from scratch using Ruby on Rails.

***
### Contents
- [Tutorial Agenda](Tutorial Agenda)
- [Setup](Setup): Ruby, Rails MVC, and Bootstrap framework
- Data **[Models](Data Models)** and Associations
- **Controllers:** Request Routing
- **Views:** JSON Serializers
- Design Patterns
    - Single Table Inheritance
    - Self-Associations