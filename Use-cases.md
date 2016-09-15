# Students can make a consultation request via form.

### Preconditions
The student has navigated to the web page of the consultation request form.

### Scenario
The student fills out all the fields in the consultation request form. 

### Main success scenario
The student is displayed the message: "Request received".
The system adds the request to the list of all incoming consultation requests.

![Submit request](https://cloud.githubusercontent.com/assets/5450973/18546480/dcd86ffe-7b46-11e6-9463-b6d4dad33bf5.jpg)

# Consultant can accept a consultation request.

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