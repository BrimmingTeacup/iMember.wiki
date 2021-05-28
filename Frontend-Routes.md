### Frontend Routes

## /
This page will display all of the user's lists, tasks, navigation bar, completed/incomplete tasks, and a logout button. User will be able to edit/delete lists and edit/delete/complete tasks.
* GET ``` / ``` 
* DELETE ``` /lists/:id ```
* DELETE ``` /task/:id ```
* POST ```/task```
* PATCH ```/task/:id```


## /login
This page displays the login/signup buttons. 
* GET ```/login```
* POST ```/login```

## /signup
This page displays the signup form. This page includes inputs where user can fill out their information and create a new account. This page will include 'create' and 'log in' buttons.
* GET ```/signup```
* POST ```/signup```


## /lists/create
This page will display an input where user can enter the name of the new list. This page will include an 'add' and 'cancel' buttons.
* POST ``` /lists/create ```

## /lists/:id
This page will display the list that the user has selected from ```/```. User will be able to edit/delete lists from this page.
* PATCH ```/lists/:id```
* DELETE ``` /lists/:id ```