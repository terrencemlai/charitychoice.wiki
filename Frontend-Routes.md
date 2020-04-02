* `Root`
    * `App`
        * `NavBar`
        * (main components here)
        * `Footer`

To be rendered between NavBar and Footer:
* `/`
    * `Splash`
* `/projects/search`
    * `ProjectsIndex`
        * `ProjectsIndexItem`
        * Note: Planning to have the "favorite" feature built into the item component
* `/projects/:id`
    * `ProjectInfoComponent`
    * `ProjectActivityComponent`
* `/projects/:id/donate`
    * `DonateForm`
* `/