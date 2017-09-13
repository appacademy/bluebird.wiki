# React Component Hierarchy

## General
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage` (all other Components are rendered inside here)
    + `Footer`

## Chirps
+ `ChirpIndexContainer` + `ChirpIndex`
  + Route: `/#/dashboard`
  + State: `chirps`
  + Components:
      + `ChirpIndexItem`
        + State: `chirps[:id]`

+ `ProfileIndexContainer` + `ChirpIndex`
  + Route: `/#/users/:userId`
  + State: `chirps`
  + Components:
    + `ChirpIndexItem`
      + State: `chirps[:id]`

+ `ChirpShowContainer` + `ChirpShow`
  + Route: `/#/chirps/:chirpId`
  + State: `chirps[:id]`

+ `ChirpFormContainer` + `ChirpForm`
  + Route: `/#/chirps/new`
  + State: none

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: none

## UsersSearch
+ `UserSearchIndexContainer` + `UserSearchIndex`
  + Route: `/#/`
  + State: none
  + Components:
    + `UserSearchIndexItem`
    + State: none
