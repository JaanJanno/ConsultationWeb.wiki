# Project vision
## What is the goal of the application?
Help the consultants of [AVOK](http://www.maailmakeeled.ut.ee/et/avok) to manage consultation requests. Collect data to provide statistics about consultations for AVOK.
## What is AVOK?
AVOK, which stands for "Centre for Academic Writing and Communication" in translation, is a department in the University of Tartu which aims to help students with their academic expression in writing and speech. They help students by conducting consultations for students, who need help in various forms of writing and speech in their academic works.

## Who is going to use it?
AVOK consultants and admins. Students requiring consultations.
Admin is the person with highest privileges in the system, who can see the statistics and has all the rights of a consultant.
Consultants are the users who received requests from students and set an appointment with them. They provide advice about the student's issue.
## What problem it will solve or what opportunity is it meant to exploit?
Currently, the procedure starts with an online request from student, but the rest of procedure is done manually. Such a system is hard to manage in setting appointments, or managing the consultants. Also, the client needs a system to collect the data about consultations and provide statistical report to the employers.
## What type of system will this project be?
Web application that will provide a platform for consultation management.

# Requirements

1. Students shall be able to make a consultation request via form.
 1. The form presents to the user some necessary data fields about what they need consultation about. 
 1. The information contains, in this order, the name, email, study programme (example Software Engineering), study level (previously level), department, language, text type, file upload, additional comments. 
 1. Study programme, text type are text fields.
 1. Study level is a dropdown list with options like 1st year Bachelors, 2nd year Bachelors, 3rd year Bachelors, x year Masters, Doctor.
 1. Department and language are a dropdown lists. 
 1. All form elements must have a tooltip to display help text.
 1. A sketch describing the form can be found on the following link: [https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg](https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg)

1. Student shall be able to upload his work along with the request.
 1. The form for submitting a consultation request contains a button, which prompts the user to pick a file, which is relevant to the consultation (a thesis sketch for example, which the student need help with).
 1. The maximum file size is 50 MB.
 1. A sketch, which shows the file upload button as well, describing the form can be found on the following link: [https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg](https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg)

1. Student shall be able to  fill a feedback form after consultation.
 1. The feedback for is delivered to the student by email. The email provides a link towards the web application, which the student can fill.
 1. The student feedback form covers questions about: whether the student has had peer consultation before, whether it was useful, if needed support was provided, if the student will come again and whether the student has suggestions or comments.
 1. After filling the form, the student can push a Submit button, which concludes the process.
 1. A sketch, which shows example contents for the form, can be found on the following link: [https://cloud.githubusercontent.com/assets/5450973/19147574/6853042e-8bc1-11e6-881a-5c67fccd8837.jpg](https://cloud.githubusercontent.com/assets/5450973/19147574/6853042e-8bc1-11e6-881a-5c67fccd8837.jpg)

1. System shall be able to sends a reminder e-mail to student about time of consultation.
 1. The email will be sent after the consultant has set a time for the consultation.
 1. The email will contain the time and place of the meeting.

1. Consultant shall be able to see all consultation requests in a list.
 1. The consultant sees a list that contains all the consultation requests the students have submitted, which have not yet been accepted by another consultant.
 1. The list provides basic information about each of the requests in the list view.
 1. The list allows the user to press on a specific entry for more exact details regarding the request.
 1. The view provides a button for retrieving files attached to the requests.
 1. The view provides a button for accepting the requests.
 1. The following sketch describes the information the view must contain and the available buttons with an example. [https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg](https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg)

1. Consultant shall be able to download the file added with the request.
 1. The yet unaccepted consultation requests list view provides a button for retrieving files attached to the requests.
 1. The following sketch describes the information the view must contain with an example. [https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg](https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg)

1. Consultant shall be able to accept a consultation request.
 1. The yet unaccepted consultation requests list view provides a button for accepting requests.
 1. The following sketch describes the list view and shows an example of the accept button. [https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg](https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg)

1. Consultant shall be able to see all his/hers accepted consultation requests without appointment.
 1. This view is identical the unaccepted consultation requests view in all aspects except the fact the accept button in replaced with a button to determine a consultation.

1. Consultant shall be able to set a time for consultation.
 1. The "accepted consultations without appointment" view provides a button for each of its entries for setting a time for the consultation. After pressing the button, a view with a calendar is presented from which the consultant must pick the agreed upon time.
 1. The view is accessible from an accepted consultation details page.

1. ~~Consultant shall be able to reject a previously accepted consultation.~~
 1. A list view is provided, that allows the consultant to reject consultations that have not yet happened.

1. Consultant shall be able to see a list of all his pending appointments.
 1. A view is provided, that shows the appointments that have been agreed upon for consultations. The list provides the basic information about the request as other view and in addition the time of the appointment.
 1. A button is provided to select another time for the appointment. This works identically to the time picker in "accepted consultations without appointment" view.

1. ~~Consultant shall be able to edit the time of an appointment.~~
 1. A button is provided in the pending appointments list to select another time for the appointment. This works identically to the time picker in "accepted consultations without appointment" view.

1. Consultant shall be able to see a list of past appointments without a submitted report.
 1. After appointments have taken place, the consultation requests move to this list view.
 1. The entries in this list have a button, which leads to a feedback form about the consultation. The consultants must fill such a form for each consultation they have provided to the students.

1. Consultant shall be able to fill a report after consultation.
 1. Consultant can navigate to fill out a feedback form by going to the "past appointments without a submitted report" view.
 1. When clicking on them, they are presented with a form, which prompts them for information regarding the consultations.
 1. The feedback from contains questions about: element of discussion, materials, what was covered in consultation, short summary of consultation and several post consultation questions. The consultant can suggest a new consultation, mark whether a new appointment is scheduled and set the time and new consultant.
 1. A sketch regarding the contents of this form can be font behind the following link. [https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg](https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg)

1. ~~Consultant shall be able to see statistics about his past consultations.~~
 1. The system will provide statistics that take into account all the consultations that have taken place.
 1. The statistics can be over a period of time specified by the user (monthly, yearly).
 1. **The exact needs still need to be specified by the customer.**

1. Consultant shall be able to see a list of materials.
 1. A list view is provided, that contains materials relevant for providing consultations.
 1. The materials don't exist on the server, but are link towards materials that exist elsewhere.

1. Consultant shall be able to submit a re-consultation request for a student.
 1. Re-consultation can be marked when the consultant provides a post-consultation feedback to the system.
 1. The principle of this is illustrated on the bottom of the following sketch depicting the post-consultation form: [https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg](https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg)

1. Consultant shall be able to submit and auto-accept re-consultation for a student.
 1. If the consultant sets himself as the consultant for a re-consultation in the form, it is automatically accepted and added to his list of consultation requests.
 1. The principle of this is illustrated on the bottom of the following sketch depicting the post-consultation form: [https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg](https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg)

1. Admin shall be able to see general statistics about consultations.
 1. The system will provide statistics that take into account all the consultations that have taken place.
 1. The statistics page is accessible from the left side menu at /statistics
 1. There are 4 info boxes visible: Incoming requests for time, accepted requests for time, scheduled meetings for time and completed for time. The info boxes show the status change for this period. The statistics can be over a period of time specified by the user (today, weekly, monthly, all time).

1. ~~Admin shall be able to filter statistics by time.~~
 1. The statistics can be over a period of time specified by the user (today, weekly, monthly, all time).

1. Admin shall be able to export statistics in csv format.
 1. In the statistics view, there exists a button for exporting the data in csv format to download.

1. Admin shall be able to manage consultant accounts.
 1. The admin can add, activate and deactivate accounts of consultants.

1. Admin shall be able to edit the list of materials.
 1. The admin has a list view, that supports adding entries to the materials list view.
 1. As the materials list is a collection of links, the admin can change the links.

1. System shall authenticate users based on their roles.
 1. The systems supports 3 kinds of users. **Unauthenticated users** can submit consultation requests (students), **consultants** can do the consultation process for requests they have accepted and **admins** have access to the overall statistics of the consultation process in addition.

1. Users shall be able to see a detail view for consultation requests.
 1. It contains all the data regarding the request from the model.
 1. Dates for requesting, accepting, arranging appointment and completion.
 1. Feedback from student and consultant in the bottom for completed consultations.
 1. If it is a re-consultation it has a link to the previous consultation.
 1. If a re-consultation takes place for it, it has a link to it.
 1. Name of consultant who accepted the request.

1. The admin can see the meeting schedule of all the consultants
 1. The meeting schedule is displayed as a calendar.
 1. The schedule is visible at /statistics, under the general statistics info boxes.
 1. The calendar will display the time, place and consultant of the meeting. 
 1. The calendar item is clickable and will link to the consultationRequest details page.
 1. The calendar is filterable by consultant.

1. The admin can see all completed consultations
 1. The consultations are visible in a list.
 1. The URL is /requests/admin/COMPLETED
 1. Each consultation has a details button, that will show the details.
 1. The columns are name, consultant name, consultant feedback YES/NO, student feedback YES/NO, details button.

1. The consultant can see all their completed consultations
 1. The consultations are visible in a list.
 1. The URL is /requests/COMPLETED
 1. Each consultation has a details button, that will show the details.
 1. The columns are name, consultant name, consultant feedback YES/NO, student feedback YES/NO, details button.

1. All users of the system can select a display language
 1. The languages are English and Estonian

1. Administrators shall be able to create new accounts
 1. Administrator enters the email of the new consultant/admin
 1. The system sends an URL to the email for setting up the account to the user.

1. Users can set up their accounts from form URL received in email
 1. The user is presented with a form to set all user information.