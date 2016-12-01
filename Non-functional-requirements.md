## Technology
* Backend web server is written in Java/Spring framework.
* Frontend is written using Thymeleaf.
* Servers are hosted on Heroku for development phase. If the University of Tartu provides means of hosting, they will be hosted on their server.
* Database is PostgreSQL.
* CVS: GitHub
* HTML5 standard is used
* Lombock is used to generate boilerplate codes.

## Measurable non-functional requirements
1. The language of the application shall be  in English primarily.
2. The server shall be able to handle ~30 consultation processes per month.
3. ~~The front-end shall support Android version 4+ mobile devices.~~ Not needed, requirements changed
4. Version 53+ of Chrome, version 49+ of Firefox and version 11+ of Internet Explorer shall be supported.
5. The code quality shall allow other programmers to maintain the code later.
6. Code shall be written in a modular fashion to simplify unit testing.
7. The web engine shall stay active for 30 minutes after last activity. (Heroku environment)
8. The web engine shall be active for 1000 hours per month. (Heroku environment)
9. The code must be open source and accessible in a public repository.
10. TravisCI continuous integration shall be used.