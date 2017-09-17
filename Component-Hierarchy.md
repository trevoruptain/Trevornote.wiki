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
    * `NavButton`
    * `NavButton`
    * `NavButton`

### NoteSidebar
  * `NoteSummary`
  * `NoteSummary`
  * `NoteSummary`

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