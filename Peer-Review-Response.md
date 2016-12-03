## [Peer review](https://github.com/pardiralli-dev/pardiralli/wiki/Peer-review) for this project

> Although in general, the MVC project structure is neatly followed, one anomaly can be found: the duplication of folders called domain and repository. There are two of those each; one set of those can be found within the ee.avok.consultation folder and the other one within ee.avok.consultation.auth folder.

For Jaan to explain.

> Heroku environmental variables should not be located within a separate file (HerokuConfiguration) as they currently are, but should instead be defined within the application.properties file

Heroku properties are loaded like that because the file was written for a previous course. And since it works, no need to write new code.

> There are antipatterns, due to which in some of the controllers (e.g. the method SubmitStudentFeedBackForm in the FeedbackController.java file) authentication is checked remotely - this allows people who are not actually authenticated to get unauthorized access.

The controller handles the student feedback and they don't have an account on the system. As such, they are authenticated with a unique UUID that is only used for this form.

> Useless code: the CSS file style.css contains definitions of a wide range of colours which appear to never be used anywhere in the project.

 We have used an open source css project called [miminium](https://github.com/akivaron/miminium). The harsh reality is that the project has three team members and none of us are front-end or designer guys. Therefore the best and only plan is to find a good CSS template on the internet and just use it. This CSS should never be modified as we have no idea how it works. 

> Inline scripts are used - this is bad practice.

The HTML was cleaned of inline scripts and other bad elements. [#135](https://github.com/JaanJanno/ConsultationWeb/issues/135)
Calendar was refactored. [#122](https://github.com/JaanJanno/ConsultationWeb/issues/122)

> The password in the Account.java file is held as a plain String with no security. We recommend using at the very least the @Password annotation of Java Spring.

Jaan to explain

> Another big problem is manual session handling. It should never be necessary - Spring has built-in methods to handle sessions. Building session handling manually means that security flaws may easily be introduced. Currently random Strings are generated for session keys, which could easily be done with Spring’s own methods, which have been tested and are known to work securely.

Jaan to explain

> Local passwords and usernames are held as plain Strings in the application-postgres.properties and application-tests.properties files. While this is not much of a security risk as these are local variables, hardcoding database’s credentials within configuration files in not good coding style.

Don't care. If you can hack into my local DB, then we'll talk.
Specifing local DB passwords in a properties file makes development a lot easier. If it was a enviroment variable, setting it up would not be an easy process. 

> There are some comments present at HTML files - this can be useful information to an attacker. For example, they can see that Thymeleaf is used.

If someone wants to hack us, they can just go to our open-source repository and look there for weaknesses.

> The code is barely commented - this can become an issue with maintenance.

We follow [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity).

> Without knowing any of the actual usernames and passwords, we were able to log into the system with our first guess (username: admin and password: admin). While we realize this is O.K. during the building process, since the application is technically live right now, too, this username-password pair should be changed or deleted.

This admin account is used only during development and will be removed in the final release. This will also happen with Testy McTestface. Issue [#130](https://github.com/JaanJanno/ConsultationWeb/issues/130)

> Estonian and English are used interchangeably within the application. The application should be fully in one language or the other. Being “primarily” in one language - as specified in the non-functional requirement no. 1 - is not good style. We recommend settling in on one language: the application should probably be in Estonian and the code might be in English, for example.

The requirement was badly worded. The main language of the application would be English, with an Estonian localisation available.

> HTML files contain inline style elements, which is bad practice.

They are used where the Miminium theme creator used them. Other were removed prior to the completion of the 4th iteration.

> There are HTML validation problems: one page has a table which has a form element as its child. Forms are not allowed to be inside of a table. We recommend the team to run their application through HTML and CSS validators to eliminate this and other similar problems.

Was fixed. It would have been nice to know the name of that page.

> Javascript files are linked at the ends of HTML files, even though they should be linked in the head tag.

Optimizing the page http://stackoverflow.com/questions/5329807/benefits-of-loading-js-at-the-bottom-as-opposed-to-the-top-of-the-document

> Postgres database profile

The database is optional as specified in the readme. The application has the database driver and configuration files to connect to that database. The database should be specified as such spring.profiles.active=postgres

> Functional requirement no. 1.6 is not covered.

Tooltips are where they are needed, the wiki is wrong. 

> Requirement 2.2 is not covered either: we successfully uploaded a 6 GB file.

????

> Requirement 31 is not covered: when adding a new account at the accounts/manage page, it breaks. We tried to insert new account with the email test@test.com - after inserting the e-mail, a generic whitelabel error page with the message “Post not supported” appears.

Not implemented. Not in release notes. Completed for 4th iteration.

> We did not receive an email about the meeting time and place after admin had set it (requirement no. 4).

Not implemented. Not in release notes. Completed for 4th iteration.

> Exporting statistics to a CSV file does not work as specified in requirement 21.

Not implemented. Not in release notes. Completed for 4th iteration.

> The authentication system does not fully work yet: when one logs in and creates a new request, then, after submitting it, they are logged out of the system automatically, as though they never had logged in. After pressing Submit, we recommend conducting a test to see whether the current user of the session is logged in or not.

The "Create request" button is in the sidebar only for development and will be removed at release. Creating requests isn't done by consultants, so it's not an issue.

> After trying to insert consultant feedback at the page /requests/2/consultantfeedback, a popup was displayed that thanked us for our report, but then a whitelabel error message apeared displaying error 500: (type=Internal Server Error, status=500). could not execute statement; SQL [n/a]; nested exception is org.hibernate.exception.DataException: could not execute statement

How did this exception occur? Were all fields of the form filled?

> An administrator can set a meeting in the past (on the page /setmeetings)

We give our users full freedom to do whatever they want in the system.

> There is a visual design issue - note the form field labels overlapping with the fields themselves:

In chrome in case the user saves username and password in the browser, Chrome sets these values in the input fields and it leads to the problem they mentioned.

> When trying to click on My Profile or My Calendar (from the menu that appears after logging in and hovering your mouse on the admin’s profile picture on the upper right corner), nothing happens.

Removed for 4th iteration.

> When trying to log in with an incorrect username and password, the system does not display a error message.

????????????

> Error handling concerning illegal URLs is missing: when trying to display a subpage, which does not exist, a generic whitelabel error message is displayed. A custom error.html file should be made.

??????????????

> Screen sizes do not work: elements of the webpage often do not relocate logically and stop following their proper order.

??????????????

> When turning off Javascript, the clock on the administrating user’s page does not work. In addition, when refreshing the page, the clock can be seen displaying the time 21:00 for half a second.

That's because the clock uses Javascript and has a default value. 

> Empty materials can be inserted on the materials page.

?????????????