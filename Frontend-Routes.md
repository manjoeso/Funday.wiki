## Organization for Frontend Components:
* Root 
    * App
        * NavSideBar

## If not logged in:

* `/`
    * `SplashContent`
        * `LoginHeader`
        * `JoinPrompt`
* `/login`
        * `LoginForm`
## If logged in: 

* `/` (exact)
    * Redirects to `/home`
* `/home`
    * TaskForm
    * TasksIndex
        * TasksIndexItem
## Modals

