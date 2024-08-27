# BASIC FUNCTIONALITY

## User
Since the Data we are handling contaings sensitive information -Client's Name, budget- the user can only see his/her own projects, in order to interact with the site the user needs to be logged in.
Once the User has logged in, it will be taken to the Homepage, there the User will be able to:

* See the current projects, the project card will display project name, client name, start date, completion date, and a cover image for easy identification.

* If the User cliks a project card it will be taken to the Project Details page where all of the projects details will be displayed -see projects section-

* For convenience the User will be able to ADD, EDIT and DELETE Projects directly in the Homepage.

## Projects
Once the User has successfully logged in, the User will be able to Add a project, each project is composed of the following:
* projectManagerId: It will be set to the current User's ID
* coverImage
* name
* clientName
* description
* budget
* startDate
* completionDate
* projectImages
