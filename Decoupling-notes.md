List of functions and processes which should be removed from cica-web:

* "Back button" flow - Currently CW works out what URL to assign to the back button based on a number of conditions.
* Submission status polling - CW polling the DCS for the submission status. End to end flow should be considered.
* Form submission URL - CW currently works out what URL to assign the continue button based on a number of conditions
* Removal of "unwanted" answers - CW currently deletes user input based on whether or not its considered part of the journey, eg contact pref page.
* Dependency on Pag IDs - CW current will not work without a thorough knowledge of the schema page IDs
* Questionnaire name - CW is currently hard coded to create a questionnaire of a particular template name.
