Components are organized as shown below:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`
* `/profile/:userId`
  * `UserProfileComponent`
* `/settings`
  * `EditUserForm`
* `/projects/:projectId`
  * `ProjectComponent`
* `/start`
  * `NewProjectPrepForm / BackgroundCheckForm`
* `/projects/:projectId/edit`
  * `NewProjectForm / EditProjectForm`