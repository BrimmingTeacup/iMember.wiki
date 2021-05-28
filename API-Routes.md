# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### iMember Signup
* A user may sign up
    * ```POST /api/users/create```

### iMember Login
* A user may login.
    * ```POST /api/users/:id```

### iMember Lists
* A logged-in user may create/edit/delete one of their lists, revising the list of visible lists without causing a refresh/redirect.
    * ```DELETE /api/users/:id/lists/:id/delete```
    * ```POST /api/users/:id/lists/create```
    * ```PATCH /api/users/:id/lists/:id/edit```
    

### iMember Tasks
* A logged-in user may create/edit/delete one of their tasks, revising the list without causing a refresh/redirect.
    * ```DELETE /api/users/:id/tasks/:id/delete```
    * ```POST /api/users/:id/tasks/create```
    * ```PATCH /api/users/:id/tasks/:id/edit```
    
### iMember Task Complete
* A logged-in user may check off one of their tasks, removing it from the list without causing a refresh/redirect.
    * ```POST /api/users/:id/tasks/:id/create```
    * ```DELETE /api/users/:id/tasks/:id/delete```
