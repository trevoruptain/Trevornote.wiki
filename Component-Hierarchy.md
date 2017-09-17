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
      * State: `notes`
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

### NotebookSidebar
  * `Notebook`
    * `Note Summary`
    * Route: `/#/note/:id`
    * State: `notes.id`
### TagSidebar
  * `Tag`
    * `Note Summary`
    * Route: `/#/note/:id`
    * State: `notes.id`

### OverlayComponents
  * `ShortcutOverlay`
    * `ShortcutLink`
      * Route: `/#/type/:id`
  * `NotebookOverlay`
    * `NotebookFilter`
    * `NotebookListItem`
      * Route: `/#/notebooks/:id`
      * State: `notebooks.id`
  * `TagOverlay`
    * `TagFilter`
    * `TagItem`
      * Route: `/#/tags/:id`
      * State: `tags.id`
  * `CreateNotebookContainer`
    * `CreateNotebookForm`
      * Route: `/#/notebooks/new`
  * `CreateTagContainer`
    * `CreateTagForm`
    * Route: `/#/tags/new`

### NoteHeader
  * `AddShortcut`
    * Route: `/#/shortcuts/new`
  * `NoteInfoContainer`
    * `NoteInfo`
  * `FullScreenButton`

### NoteToolbox
  * `EditNotebookDropdown`
    * State: `notes.id.notebook`
  * `EditTagCreator`
  * `NoteTitle`
  * `Quillbox`