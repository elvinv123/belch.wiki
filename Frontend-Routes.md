* `Root`
  - `App`
     - `NavBar`
     - (main component goes here)
     - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  - `NewBusinessesComponent`
  - `RecentActivityComponent`
* `/login`
  - `SessionForm`
* `/signup`
  - `SignupForm`

* `/businesses/:businessId`
  - `BusinessComponent`
  - `ReviewIndex`
     - `ReviewIndexItem`
  - `ReviewForm`