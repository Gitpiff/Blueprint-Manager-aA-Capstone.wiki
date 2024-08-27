# BASIC FUNCTIONALITY

## User
Since the Data we are handling contaings sensitive information -Client's Name, budget- the user can only see his/her own projects, in order to interact with the site the user needs to be logged in.
Once the User has logged in, it will be taken to the Homepage, there the User will be able to:

* See the current projects, the project card will display project name, client name, start date, completion date, and a cover image for easy identification.

* If the User cliks a project card it will be taken to the Project Details page where all of the projects details will be displayed -see projects section-

* For convenience the User will be able to ADD, EDIT and DELETE Projects directly in the Homepage.

## Projects
### Add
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

Once the project has been created, it should appear in the homepage

### Edit
If the users needs to, the project can be updated, once the user has clicked the edit project button in the homepage, an Edit Project Modal should appear with the selected project's pre-populated data -except projectManagerId-
* coverImage
* name
* clientName
* description
* budget
* startDate
* completionDate
* projectImages

### Delete
User will be able to delete a project, when the user clicks the delete button located in the project card a delete confirmation modal should appear requesting the user to confirm the deletion of the selected project.


## Project Images
Each project will have a set of images that will help the user identify the project, they can be used to see the progresion of the work done, or as a reference for what the client may need. In the Project Details page, there will be a gallery containing all of the current project's images, on hover each image will display two buttons, one for editing the image, and another one for deleting it

### Add
In order to add Images to the project, the user will need to have selected a project, once selected there will be a button in the Project Details page with the label "Add Image", once that gets clicked a Modal should appear requesting the url of the image
* projectId: -We get this from the current projectId -
* url

### Edit
The user can edit the images, for example uf by accident an image belonging to project 3 was added to project 5 the user will be able to simply type the correct project number and the image should be moved to the correct project
* projectId
* url

### Delete
The User can click the delete button in the image, on click a Delete confirmation modal should appear, if user confirms deletion the image will be removed from the project.


## Employees
Each Project will have employees asignated specifically to one project, in the Project Details Page at the bottom of the page under the project's description there will be a set of employee cards displaying the following information of each employee: 
* firstName
* lastName
* jobTitle
* hireDate
* contactNumber
* email
* salary
* picture
      
## Add
User will be able to add Employees by clicking the -Add Employee- button in the Project Details Page.
On Click there will be a Modal requesting the following information:
* firstName
* lastName
* jobTitle
* hireDate
* contactNumber
* email
* salary
* picture


## Edit
When hovering the Employee card, the User will have the option of editing the selected Employee by clicking the pencil icon in the Employee card, once that heppens a Modal will display a from with the following prepopulated data:
* firstName
* lastName
* jobTitle
* hireDate
* contactNumber
* email
* salary
* picture
* projectId

If an employee needs to be reassigned to another project, the User has the option of typing the new projectId and the employee will be reassigned.

## Delete
When hovering the Employee card, there will be an icon in the shape of a trash can that will give the user the option of removing that employee from the project, once that icon gets clicked there will be a Remove Employee Confirmation Modal to make sure the User wants to remove the selected Employee.


