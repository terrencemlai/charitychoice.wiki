* `Root`
    * `App`
        * `NavBar`
        * (main components here)
        * `Footer`

To be rendered between NavBar and Footer:
* `/`
    * `Splash`
* `/projects/search`
    * `ProjectIndex`
        * `ProjectItem`
        * Note: Planning to have the "favorite" feature built into the item component
* `/projects/:id`
    * `ProjectShow`
    * `ProjectActivity`
* `/projects/:id/donate`
    * `DonateForm`
* `/schools/:id`
    * `SchoolsItem`
        * `ProjectsItem`
        * `TeachersItem`
* `/teachers/:id`
    * `TeachersShow`
        * `ProjectsItem`
* `/signup`
    * `SignupForm`
* `/login`
    * `SessionForm`

