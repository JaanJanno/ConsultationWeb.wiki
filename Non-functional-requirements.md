## Technology
* Web server is written in Java/Spring framework.
* Server is hosted on Heroku for development phase. If the University of Tartu provides means of hosting, it will be hosted on their server.
* Database is PostgreSQL.
* CVS: GitHub
* HTML5 standard is used

## Measurable non-functional requirements
1. The language of the application is primarily English.
2. The server must be able to handle ~30 consultation processes per month.
3. The front-end must support mobile devices.
4. Latest versions of Chrome, Firefox and Internet Explorer are supported.
5. The code is of a quality that allows other programmers to maintain the code later.
6. Code must be written in a modular fashion to simplify unit testing.
7. The web engine must stay active for 30 minutes after last activity. (Heroku environment)
8. The web engine must be active for 1000 hours per month. (Heroku environment)
9. The code must be open source and accessible in a public repository.
10. The HTML must be valid XML (because Thymeleaf requires it).