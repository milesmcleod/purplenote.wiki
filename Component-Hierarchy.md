# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `FrontPage`
    * `Home`

## FrontPage

### Navbar
* `NavBar`
  * Exact Route: `/#`
  * Components
    * `Explore`
    * `LogInContainer` + `LogIn`
      * State: `errors`, `session`

### FrontPageBody
* `FrontPageBody`
  * Exact Route: `/#`
  * State: `errors`
  * Components
    * `SignUpContainer` + `SignUp`
      * State: `errors.sessionErrors`
    * `BusinessPitch`
    * `WhyPurplenote`
      * A `<ul>` of reasons why Purplenote is the best.
      * A `<Link to=""  />` `SignUpContainer` + `SignUpModal` (different from `SignUp` component, same functionality)
      * `TipsAndStories`

### Footer
*`Footer`
  * Exact Route: `/#`
  * This component will only be rendered on the home page.

**Note:** All other components are rendered inside of `Home`...

## Home

### Sidebar

* `Sidebar` (show/hide)
  * Route: '/#/home'
  * State: `entities`
  * Components:
    * `BarNav`
      * Contains several `<ul>`'s that hold buttons that show the following components
    * `NotesNav`
      * State: `entities.notes`, `entities.notebooks`
      * Components:
        * `NotesHeaderContainer` + `NotesHeader` (only show when a notebook is selected in `Notebooks`)
          * Route: `/#/home/:notebookId`
          * State: `entities.notebooks[:id]`
        * `NotesIndexContainer` + `NotesIndex`
          * State: `entities.notes`, `entities.notebooks`
          * Always visible, except when `SideBar` is hidden by fullscreen option in `Note` component
          * Components:
            * `NotesIndexItemContainer` + `NotesIndexItem`
              * State: `entities.notes[:id]`
    *`NotebooksNav`
      * State: `entities.notebooks`, `entities.trash`
      * Components:
        * `NotebooksHeader`
          * Components:
            * `NotebooksSearchContainer` + `NotebooksSearch` `//not sure about how this will be implemented`
            * `NewNotebookModalContainer` + `NewNotebookModal`
        * `NotebooksIndexContainer` + `NotebooksIndex` (show/hide)
          * State: `entities.notebooks`
          * Components:
            * `NotebooksIndexItemContainer` + `NotebooksIndexItem`
              * State: `entities.notebooks[:id]`
            * `TrashContainer` + 'Trash'
              * State: `entities.trash`
    * `Shortcuts` (show/hide)
    * `Tags` (show/hide)
    * `User` (show/hide)