##  The team has gone through the project lifecycle and evaluated the progress
### Tõnis
The end result of the project is what we envisioned at the start. The core functionalities are present and the application has been delivered to the client. Considering that the team had only three members, it is remarkable we managed to do all the stuff we did with such a high grade.

The project turned out like I envisioned it from the start of September - a simple Spring and Thymeleaf application, despite all the internal challenges we faced.

### Salman
This project has been done in 4 iterations, and we have met our customer in each iteration, to make sure we consider his point of view in the project as it goes on. We started with definition of main usecases, non-functionality requirements in the first iteration. In each iteration, we provide some new functionalities. The core functionalities which get implemented are _**submitting a request, schedule the request, receive feedback, extract statistics**_.    

### Jaan
I'm generally happy with the result. The end result is pretty much what we agreed to in the beginning with the customer.

##  What should have been done differently
### Tõnis
First I would say that the progress would have been much quicker and with better quality had only me and Jaan done the project together. It would have much less stressful for everyone involved.
Secondly, I should have insisted on code reviews and proper acceptance testing for each issue closed as it would have uncovered many shortcomings with the UI (such as why it doesn't work on mobile, better UI design etc.).
Third, I think the decision to try Angular was a mistake that cost us a week of valuable development time. In the end we went back to use the simplest solution with Thymeleaf.

### Salman
We tried to follow the agile models in the development phase, so we tried to provide less documentation, and informal meetings. Maybe, we should add more documentation like the state diagram of a request, or BPMN of the whole process (this one is done later). In the future, this system maybe get maintain not by this team, so extra documents can be useful.

Also, we first tired to make a REST application, but later we changed our mind and remove all the REST related codes. It is always useful, to have a REST application, I think, we could simply left the REST codes, or at most comment them out.

### Jaan
What I'm a bit unhappy with is that the code is quite sparsely commented. Probably comes from the fact that we have 1 member less in the team, so some things needed to be rushed more.

##  What decision should have been made at which stages

### Iteration one:

Should not have tried to implement separate REST backend and Angular frontend in the beginning, but gone with the simpler Thymeleaf approach - this cost a fair bit of time.

### Iteration two:

### Iteration three:

### Iteration four:

##  What went well
We successfully managed to develop the whole application. The customer is also satisfied with the final product.

We had weekly meetings on Thursdays after the tutoring session during which the tasks were assigned for the next week and iteration. It was very important to have at least one meeting every week.

Overall, we got everything done well, which is reflected in our grades.

## What kind of changes were made and what triggered those changes
The original plan was for Jaan to be the team lead. As time went on, Tõnis took on more responsibilities, until he was the de facto team lead.

The original architecture of the application was a simple Spring application with Thymeleaf. At the insistence of Salman we decided to go with a REST server with the frontend written in Angular 2 and Typescript. This experiment lasted a week and failed. To meet the 2nd iteration deadline we had to go back to the less complex Spring/Thymeleaf approach.

##  Customer's opinion present about what are his/her plans with the project after the course finishes

Currently, the customer and his co-workers are using the application, but not yet with actual students as far as we know.

The costumer has hinted that the application could be developed further. We'll see if that actually happens.