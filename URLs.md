# THIS PAGE SHOULD BE KEPT UP TO DATE WITH THE CURRENT VERSION OF THE APPLICATION
## Index page
/ /index


# Requests
/request - Create consultation request

## See requests
/requests - All incoming requests for all consultants. Cookie for id. Defaults to status INCOMING

/requests/all - admin specific. see all requests in various stages. May accept parameters. 

/requests/accepted - All accepted requests by logged in consultant. Cookie for id

/requests/closed - All closed requests by logged in consultant. Cookie for id

## Detail
/requests/detail/{id}

## Edit request
/requests/edit/{id} - get, Post



# Feedback forms
/feedback/consultant?requestID=consultationRequest

/feedback/student?id=12&hash=dfdfgnk


# Statistics
/statistics - all statistics
/statistics


# Account management

## login logout
/login

/logout

/accounts - General page for one user

/accounts/manage - Admin specific. See all accounts. Activate/deactivate

/accounts/create - Admin view to create new account

/accounts/edit