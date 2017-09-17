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
    * `OverlayContainer`
  * `NoteContainer`
    * `NoteHeader`
    * `NoteToolbox`

### NavBar
  * `NavButtonContainer`
    * `NavButton`
      * Route: `/#/shortcuts`
      * State: `shortcuts`
    * `NavButton`
      * Route: `/#/notes`
      * State: `notes` `notebooks` `shortcuts` `tags`
    * `NavButton`
      * Route: `/#/notebooks`
      * State: `notebooks`
    * `NavButton`
      * Route: `/#/tags`
      * State: `tags`

### NoteSidebar
  * `NoteSummary`
    * Route: `/#/note/:id`
    * State: `notes.id`

### OverlayComponents
  * `ShortcutSidebar`
    * `ShortcutLink`
  * `NotebookSidebar`
    * `NotebookFilter`
    * `Notebook`
  * `TagSidebar`
    * `TagFilter`
    * `TagLetterIndex`
  * `CreateNotebookOverlay`
    * `CreateNotebookForm`
  * `CreateTagOverlay`
    * `CreateTagForm`

### NoteHeader
  * `AddShortcut`
  * `NoteInfo`

### NoteToolbox
  * `NotebookDropdown`
  * `TagCreator`
  * `Toolbox`