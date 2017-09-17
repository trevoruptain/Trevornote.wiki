## Functional Component Hierarchy
* `Root`
  * `MainPage`
  * `SessionPage`
  * `App`

## MainPage
  * `NavBar`
    * `SessionButtonsContainer + SessionButtons`
      * State: `session`
  * `Body`
    * `IntroText`
    * `SessionFormContainer`
      * `RegistrationForm`
        * Route: `/#/signup`
          * State: `errors.registration`
  * `Footer`

## SessionPage
  * `SessionFormContainer`
    * `RegistrationForm`
        * Route: `/#/signup`
          * State: `errors.registration`
    * `LoginForm`
      * Route: `/#/login`
        * State: `errors.login`

## App
  * `NavContainer`
    * `NavBar`
    * `NoteSidebar`
    * `NotebookSidebar`
    * `TagSidebar`
  * `NoteContainer`
    * `NoteHeader`
    * `NoteToolbox`