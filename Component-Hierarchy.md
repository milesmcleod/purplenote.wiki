# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `FrontPage`
    * `Home`
      * `Sidebar`
        * `BarNav`
        * `NotesNav`
        * `NotebooksNav`
        * `TagsNav`
        * `ShortcutsNav`
        * `UserNav`
      * `MainNote`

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
      * A `<ul>` of reasons why Purplenote is the best (dummy links)
      * A `<Link to=""  />` `SignUpContainer` + `SignUpModal` (different from `SignUp` component, same functionality)
      * `TipsAndStories` (dummy links)

### Footer
* `Footer`
  * Exact Route: `/#`
  * This component will only be rendered on the home page.
  * Contains several `<ul>`'s of dummy links

**Note:** All other components are rendered inside of `Home`...

## Home

### Sidebar (show/hide)
* Route: '/#/home'
* State: `entities`, `session`
* `BarNav`
  * Contains several `<ul>`'s that hold buttons that show the following components
* `NotesNav`
  * State: `entities.notes`, `entities.notebooks`
  * Components:
    * `NotesHeaderContainer` + `NotesHeader` (only show when notes are selected via `Notebooks` or `Tags`)
      * Route: `/#/home/notebook/:notebookId` or `/#/home/tag/:tagId`
      * State: `entities.notebooks[:id]`, `entities.tags[:id]`
    * `NotesIndexContainer` + `NotesIndex`
      * State: `entities.notes`, `entities.notebooks`
      * Always visible, except when `SideBar` is hidden by fullscreen option in `MainNote` component
      * Components:
        * `NotesIndexItemContainer` + `NotesIndexItem`
          * State: `entities.notes[:id]`
* `NotebooksNav` (show/hide)
  * Components:
    * `NotebooksHeader`
      * Includes button to `NewNotebookModalContainer`
      * Components:
        * `NotebooksSearchContainer` + `NotebooksSearch` `//not sure about how this will be implemented`
        * `NewNotebookModalContainer` + `NewNotebookModal`
    * `NotebooksIndexContainer` + `NotebooksIndex`
      * State: `entities.notebooks`
      * Components:
        * `NotebooksIndexItemContainer` + `NotebooksIndexItem` `//not sure if i need a container here`
          * State: `entities.notebooks[:id]`
        * `TrashContainer` + 'Trash'
          * State: `entities.trash.count`
* `TagsNav` (show/hide)
  * Components:
    * `TagsHeader`
      * Includes button to `NewTagModalContainer`
      * Components:
        * `TagsSearchContainer` + `TagsSearch` `//also not sure about how this will be implemented`
        * `NewTagModalContainer` + `NewTagModal`
    * `TagsIndexContainer` + `TagsIndex`
      * State: `entities.tags`
      * Components:
        * `TagsIndexItemContainer` + `TagsIndexItem` `//also not sure if i need a container here`
          * State: `entities.tags[:id]`
* `ShortcutsNav` (show/hide)
  * Components:
    * `ShortcutsIndexContainer` + `ShortcutsIndex`
      * State: 'entities.shortcuts', 'entities.notes', 'entities.notebooks'
      * Components:
        * `ShortcutsIndexItemContainer` + `ShortcutsIndexItem` `//and again, not sure if i need a container here`
          * State: `entities[entities.shortcuts[:id].shortcuttableType][entities.shortcuts[:id]:shortcuttableId]`
* `UserNav` (show/hide)
  * State: `entities.session.currentUser`
  * Contains a `<ul>` of dummy links

### MainNote