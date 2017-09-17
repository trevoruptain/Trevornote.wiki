## Functional Component Hierarchy
  * `Root`
    * `MainPage`
    * `SessionPage`
    * `App`

## MainPage
  * `MainNav`
    * `SessionButtonsContainer + SessionButtons`
      * State: `session`
  * `Body`
    * `IntroText`
    * `SessionFormContainer`
      * `HomeRegistrationForm`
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
      * Route: `/#/notes/new`
      * State: `notes`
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
    * `ProfileButton`
      * Component: `ProfileInfo`

### NoteSidebar
  * `NoteSummaryItem`
    * Route: `/#/note/:id`
    * State: `notes.id`

### NotebookSidebar
  * `Notebook`
    * `NoteSummary`
    * Route: `/#/note/:id`
    * State: `notes.id`
### TagSidebar
  * `Tag`
    * `NoteSummary`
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
    * State: `notes.id.notebook` `notebooks.id.notes` (new) `notebooks.id.notes` (old)
    * Routes: `/#/notes/id/update` `/#/notebooks/id/update` `/#/notebooks/id/update`
  * `EditTagCreator`
    * State: `tags.id.notes` `notes.id.tagNames`
    * Routes: `/#/tags/id/update` `/#/notes/id/update`
  * `Quillbox`
    * State: `notes.id.body`
    * Route: `/#/notes/id/update`
      * `NoteTitle`
      * State: `notes.id.title`
      * Route: `/#/notes/id/update`
  * `QuillboxDefault` (no text editing tools)
    * State: `notes.id.body`
    * Route: `/#/notes/id/update`
      * `NoteTitle`
      * State: `notes.id.title`
      * Route: `/#/notes/id/update`