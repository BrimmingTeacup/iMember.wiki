# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### iMember Signup
* A user may sign up
    * ```POST /api/users```

### iMember Login
* A user may login.
    * ```POST /api/users```

### iMember Lists
* A logged-in user may create/edit/delete one of their lists, revising the list of visible lists without causing a refresh/redirect.
    * ```DELETE /api/users/lists/:id```
    * ```POST /api/users/lists```
    * ```PATCH /api/users/lists/:id```
    

### iMember Tasks
* A logged-in user may create/edit/delete one of their tasks, revising the list without causing a refresh/redirect.
    * ```DELETE /api/users/tasks/:id```
    * ```POST /api/users/tasks```
    * ```PATCH /api/users/tasks/:id```
    
### iMember Task Complete
* A logged-in user may check off one of their tasks, removing it from the list without causing a refresh/redirect.
    * ```POST /api/users/tasks/:id/```
    * ```DELETE /api/users/tasks/:id/```
