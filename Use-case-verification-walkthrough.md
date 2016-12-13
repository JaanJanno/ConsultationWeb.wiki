#[Students can make a consultation request via form.](https://github.com/JaanJanno/ConsultationWeb/wiki/Use-cases#functional-requirement-1)

The precondition of this use case is navigating to the form. 

To do so, the student must press the "Request form" button on the index page.

![](https://cloud.githubusercontent.com/assets/5450973/21163760/8e97e98a-c19d-11e6-8792-bf7bf5c3dfe4.png)

This leads the student to the form. The student must fill the form and press the submit button for the system to register the request. 

The fields contain information regarding the type of help the student needs and optionally a file of the work the student needs help with.

![](https://cloud.githubusercontent.com/assets/5450973/21163767/96e216c4-c19d-11e6-967d-99e9ca7b1ead.png)

Once the student has submitted the form, the student is redirected back to the main page and a success message is displayed.

![](https://cloud.githubusercontent.com/assets/5450973/21163771/997a27fa-c19d-11e6-82b8-318164e510c8.png)

#[Consultant can accept a consultation request](https://github.com/JaanJanno/ConsultationWeb/wiki/Use-cases#consultant-can-accept-a-consultation-request)

The first precondition to this is, that at least one request has been submitted by a student. This was the last use case covered.

The next precondition is, that the consultant must be logged in and on incoming requests view. To reach this state, the consultant must pick the "Log in" button from the index page.

#![](https://cloud.githubusercontent.com/assets/5450973/21163786/b38022b2-c19d-11e6-8fdb-941e4bb21736.png)

The user is presented with a log in view. The log in, the user must fill the form and click "Sign in".

#![](https://cloud.githubusercontent.com/assets/5450973/21163788/b64845c4-c19d-11e6-9862-175af047ed89.png)

After logging in, the consultant is redirected to the incoming requests list view.

The consultant clicks the "Details" button for a request to obtain the content of the request.

#![](https://cloud.githubusercontent.com/assets/5450973/21163790/b88eca9c-c19d-11e6-8dbf-6b0cacae0840.png)

On the details view, the consultant can see all of the information regarding the request. 

To accept the request, the consultant clicks "Accept".

#![](https://cloud.githubusercontent.com/assets/5450973/21163792/bac31390-c19d-11e6-9c3e-70906083f05c.png)

After the consultation request has been accepted, the consultant is redirected to a list view of all his accepted requests. The request that was just accepted is now present in that list as well.

#![](https://cloud.githubusercontent.com/assets/5450973/21163795/bcab6252-c19d-11e6-9fe7-945425719a27.png)