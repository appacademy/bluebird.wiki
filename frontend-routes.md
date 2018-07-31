## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionFormContainer`
    + `SessionForm`
+ `/signup`
  + `SessionFormContainer`
    + `SessionForm`
+ `/feed`
  + `ChirpIndexContainer`
    + `ChirpIndex`
+ `/users/:userId`
  + `ProfileIndexContainer` 
    + `ChirpIndex`
+ `/chirps/new`
  + `ChirpFormContainer`
    + `ChirpForm`
+ `/chirps/:chirpId`
  + `ChirpShowContainer`
+ `/chirps/:chirpId/edit`
  + `ChirpFormContainer`
    + `ChirpForm`