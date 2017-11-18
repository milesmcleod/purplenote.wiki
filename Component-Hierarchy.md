# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## Navbar
* `NavBar`
  * **Note:** This component will only be rendered on the home page.
  * Components
    * `Explore`
    * `LogInContainer` + `LogIn`
      * State: `session`
## Footer
*`Footer`
  * **Note:** This component will only be rendered on the home page.

**Note:** All other components are rendered inside of `MainPage`