# Students can make a consultation request via form.

##Functional requirement 1##

### Preconditions
The student has navigated to the web page of the consultation request form.

### Scenario
The student fills out all the fields in the consultation request form. 

### Main success scenario
The student is displayed the message: "Request received".
The system adds the request to the list of all incoming consultation requests.

![Submit request](https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg)

# Consultant can accept a consultation request.

##Functional requirement 7##

### Preconditions
The consultant has logged in.
The consultant is on the "all incoming consultation requests page".
The is at least one consultation request in the consultation request list.

###Alternative scenario
In case that essential information is missed in the request submission is not possible.Also, an error appears to warn user to fill out the form correctly.

### Scenario
The consultant clicks on an consultation request. The request will expand to show all the details of the request. Visible will be the Download File and Accept buttons. The consultant clicks on the Accept button.

### Main success scenario
The consultation request is moved to the consultant's to-do list. The request is no longer visible in the "all incoming consultation requests page".

###Alternative scenario
In case that essential information is missed in the request submission is not possible.Also, an error appears to warn user to fill out the form correctly.

![Accept](https://cloud.githubusercontent.com/assets/5450973/18546393/66ca27b2-7b46-11e6-9a8e-19884235cfb2.jpg)

# Consultant can submit a feedback form post-consultation.

##Functional requirement 14##

### Preconditions
The consultant has logged in.
The consultant is on the "consultations awaiting feedback page".
The is at least one consultation in the appropriate list.

### Scenario
The consultant clicks on a consultation in the list. It will expand to show a form regarding the consultation. Visible will the form and Accept button. The consultant fills the form and clicks on the Accept button.

### Main success scenario
The consultation feedback request is closed and moved away from the consultations without feedback list. The request is no longer visible in the "all consultations without feedback page".

![Consultant-feedback-accept](https://cloud.githubusercontent.com/assets/5450973/19147586/76c05656-8bc1-11e6-9c2f-e1d7c2f89e9a.jpg)

# Student can submit a feedback form post-consultation.

##Functional requirement 3##

### Preconditions
The student has received an email with the feedback link.
The student has clicked the link and thus navigated to the feedback page.

### Scenario
Visible will the form and Accept button. The student fills the form and clicks on the Accept button.

### Main success scenario
The website receives the feedback and stores the answers. The consultation feedback request is done.

![Consultant-feedback-accept](https://cloud.githubusercontent.com/assets/5450973/19147574/6853042e-8bc1-11e6-881a-5c67fccd8837.jpg)