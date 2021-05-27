# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### iMemberLists
* A logged in user may delete one of their lists, removing it from the list of visible lists without causing a refresh/redirect.
    * ```DELETE /api/imemberlists/:id```
    

### iMemberTasks
* A logged in user may delete one of their tasks, removing it from the list without causing a refresh/redirect.
    * ```DELETE /api/imembertasks/:id```
    
### iMemberTaskComplete
* A logged in user may check off one of their tasks, removing it from the list without causing a refresh/redirect.
    * ```POST /api/imembertasks/:id```