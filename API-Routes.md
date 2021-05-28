# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### iMember Signup
* A user may sign up
    * ```POST /api/users```

### iMember Login
* A user may login.
    * ```POST /api/users/:id```

### iMember Lists
* A logged-in user may create/edit/delete one of their lists, revising the list of visible lists without causing a refresh/redirect.
    * ```DELETE /api/users/:id/lists/:id```
    * ```POST /api/users/:id/lists/```
    * ```PATCH /api/users/:id/lists/:id```
    

### iMember Tasks
* A logged-in user may create/edit/delete one of their tasks, revising the list without causing a refresh/redirect.
    * ```DELETE /api/users/:id/tasks/:id```
    * ```POST /api/users/:id/tasks/```
    * ```PATCH /api/users/:id/tasks/:id```
    
### iMember Task Complete
* A logged-in user may check off one of their tasks, removing it from the list without causing a refresh/redirect.
    * ```POST /api/users/:id/tasks/:id```
    * ```DELETE /api/users/:id/tasks/:id```
