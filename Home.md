# RoR IoT Tutorial Wiki

A Ruby on Rails tutorial for Internet-of-Things server applications.

This intermediate-level tutorial targets developers developing IoT applications. We assume that distributed IoT sensor devices send data to a server back-end, possibly through a message queuing broker such as [Mosquitto MQTT](http://mosquitto.org/). The data is then persisted via HTTP requests to a REST data API, and subsequently retrieved for visualization and analysis.

This tutorial describes a simple implementation of such a Web application server, using [Ruby on Rails](http://rubyonrails.org/) and hosted in the cloud, along with some development and deployment best practices. The ideal target audience would be programmers with some basic experience in developing MVC web applications.

In contrast to other [backend-as-a-service offerings](http://www.programmableweb.com/news/50-backend-apis-cloudmine-mydigitalstructure-and-quickblox/2012/10/17) such as [FireBase](https://www.firebase.com/) (recommended), this tutorial provides fine-grained access to data models and application server design and configuration.

***
Pages
- [Tutorial Agenda](Tutorial Agenda)
- [Setup](Setup): Ruby, Rails MVC, and Bootstrap framework
- Data **[Models](Data Models)** and Associations
- **Controllers:** Request Routing
- **Views:** JSON Serializers
- Advanced (optional)
    - Single Table Inheritance
    - Self-Associations
    - Background Jobs
