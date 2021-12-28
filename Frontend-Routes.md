## Organization for Frontend Components:
* Root 
    * App
        * `NavSideBar`
            * `CurrentUserWorkspace`
        * [ Main Component ]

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
* `/workspaces/:workspaceid`
    * `WorkspaceBanner`
    * `BoardForm` (option to add a board for the workspace)
    * `BoardIndex`
        * `BoardIndexItem`
* `/boards/:boardId`
    * `BoardBanner` (displays board title)
    * `ProjectForm` (option to add a project)
    * `ProjectIndex`
        * `ProjetIndexItem`
* `/projects/:projectId`
    * `ProjectBanner` (Displays project title)
    * `TaskForm`
    * `TaskIndex`
         * `TaskIndexItem`
* `/tasks/:taskId -->There will be an option to add people to a task, add a status, and due date. Does that go here?
    * `TaskBanner` 

* `/home`
    * Redirects to `/home`

## Modals
* signup
* settings

