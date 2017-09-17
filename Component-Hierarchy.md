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
        * Route: `/#/session/signup`
        * State: `errors.registration`
  * `Footer`

## SessionPage
  * `SessionFormContainer`
    * `RegistrationForm`
        * Route: `/#/session/signup`
        * State: `errors.registration`
    * `LoginForm`
      * Route: `/#/session/login`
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
      * Route: `/#/user/notes/new`
      * State: `notes`
    * `NavButton`
      * Route: `/#/user/shortcuts`
      * State: `shortcuts`
    * `NavButton`
      * Route: `/#/user/notes`
      * State: `notes`
    * `NavButton`
      * Route: `/#/user/notebooks`
      * State: `notebooks`
    * `NavButton`
      * Route: `/#/user/tags`
      * State: `tags`
    * `ProfileButton`
      * Component: `ProfileInfo`

### NoteSidebar
  * `NoteSummaryItem`
    * Route: `/#/user/note/:id`
    * State: `notes.id`

### NotebookSidebar
  * `Notebook`
    * `NoteSummaryItem`
    * Route: `/#/user/note/:id`
    * State: `notes.id`
### TagSidebar
  * `Tag`
    * `NoteSummaryItem`
    * Route: `/#/user/note/:id`
    * State: `notes.id`

### OverlayComponents
  * `ShortcutOverlay`
    * `ShortcutLinkContainer`
      * `ShortcutLink`
        * Route: `/#/user/type/:id`
  * `NotebookOverlay`
    * `NotebookListItemContainer`
      * `NotebookFilter`
      * `NotebookListItem`
        * Route: `/#/user/notebooks/:id`
        * State: `notebooks.id`
  * `TagOverlay`
    * `TagItemContainer`
      * `TagFilter`
      * `TagItem`
        * Route: `/#/user/tags/:id`
        * State: `tags.id`
  * `CreateNotebookContainer`
    * `CreateNotebookForm`
      * Route: `/#/user/notebooks/new`
  * `CreateTagContainer`
    * `CreateTagForm`
    * Route: `/#/user/tags/new`

### NoteHeader
  * `AddShortcut`
    * Route: `/#/user/shortcuts/new`
  * `NoteInfoContainer`
    * `NoteInfo`
  * `FullScreenButton`

### NoteToolbox
  * `EditNotebookDropdown`
    * State: `notes.id.notebook` `notebooks.id.notes` (new) `notebooks.id.notes` (old)
    * Routes: `/#/user/notes/id/update` `/#/user/notebooks/id/update` `/#/user/notebooks/id/update`
  * `EditTagCreator`
    * State: `tags.id.notes` `notes.id.tagNames`
    * Routes: `/#/user/tags/id/update` `/#/user/notes/id/update`
  * `Quillbox`
    * State: `notes.id.body`
    * Route: `/#/user/notes/id/update`
      * `NoteTitle`
      * State: `notes.id.title`
      * Route: `/#/user/notes/id/update`
  * `QuillboxDefault` (no text editing tools)
    * State: `notes.id.body`
    * Route: `/#/user/notes/id/update`
      * `NoteTitle`
      * State: `notes.id.title`
      * Route: `/#/user/notes/id/update`