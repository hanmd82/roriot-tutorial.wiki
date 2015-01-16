## Concepts to be learnt
* Life-cycle of a HTTP Web request - MVC architecture
* Anatomy of a RoR web application
* Code Development and Deployment (GitHub + Heroku)
* Test Driven Development (TDD)

***

### Why Ruby?
Ruby is designed to
* maximise programmer happiness - dynamic typing, *intuitive* syntax, modular plug-ins (via Ruby *gems*), meta-programming, domain-specific languages
* maximise code interoperability - it has roots in C++, Lisp and it incorporates both OOP and FP concepts and patterns
* support dynamic operation to let your code react gracefully to changes at runtime
* encourage good coding practices - separation of concerns, refactoring, DRY principles

### Why Rails?
* convention driven ([design patterns](http://en.wikipedia.org/wiki/Design_Patterns) - MVC, abstraction and delegation of functionality)
* test driven (forces test-first as a code development mentality, enables agile software development and collaboration in large and distributed teams)
* *speed* - check out the famous [15-min intro](https://www.youtube.com/watch?v=Gzj723LkRJY), takes care of the code framework (pumbling) to go faster (develop features)
* focuses on **software design**, not code regurgitation or blunt hammering


***
### Test-driving a single data model and API
* the `Node` data model
* model validations
* the `index` and `show` API endpoints and their implementation in `NodeController`
* adding query parameters
* in-browser API testing
    * local: 
        * run server: `$ rake db:migrate; rake db:seed; rails s`
        * browser URL: `http://localhost:3000/api/v1/nodes`
    * remote:
        * run server: `$ heroku run:detached rake db:migrate db:seed -a $APP_NAME`
        * browser URL: `https://$APP_NAME.herokuapp.com/api/v1/nodes`