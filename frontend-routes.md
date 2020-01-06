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
* `/projects/:userId/:project-name-in-hypens`
  * `ProjectComponent`
* `/start`
  * `NewProjectPrepForm / BackgroundCheckForm`
* `/projects/:userId/:project-name-in-hypens/build`
  * `NewProjectForm / EditProjectForm`