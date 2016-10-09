### Request creation form

Added view and logic for submitting a consultation request.

Added validation for requests.

Submitting a request now displays a message.

Added button and back-end logic for adding a file along with the request.

### Main view - list of consultation requests

Added view for displaying all incoming unaccepted consultation requests.

Added button to list for accepting requests quickly.

Added button to list for viewing additional information.

Added button with link to included file download.

### Detailed view

Added view for displaying detailed information about a consultation request.

Added button for accepting the observed request.

Added button with link to included file download.

### Security

Added view and logic for logging in.

Added button and logic for logging the user out.

Added role based authentication to main view, consultation request details view and uploads.

Authentication still needs hashing implemented for passwords in the database.

Credentials for testing can be found behind the following link [https://github.com/JaanJanno/ConsultationWeb/wiki/Test-credentials](https://github.com/JaanJanno/ConsultationWeb/wiki/Test-credentials)

### REST API - remnant from intending to use Angular in the beginning.

Added REST API call for submitting requests.

Added REST API call for accepting requests.

Added REST API call for listing requests.

Added REST API call for including a file along with the consultation request.

### Development

Set up continuous integration by using Travis CI.

Set up production server on [avok.herokuapp.com](avok.herokuapp.com)

Set up development server with automatic deployment on [consultationweb-dev.herokuapp.com](consultationweb-dev.herokuapp.com)