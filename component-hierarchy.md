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
  + State: `chirps`, `users`
  + Components:
      + `ChirpIndexItem`
        + State: `chirps[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `ChirpIndex`
  + Route: `/#/users/:userId`
  + State: `chirps`, `users`
  + Components:
    + `ChirpIndexItem`
      + State: `chirps[:id]`, `users[:id]`, `ui`

+ `ChirpShowContainer` + `ChirpShow`
  + Route: `/#/chirps/:chirpId`
  + State: `chirps[:id]`, `users[:id]`, `ui`

+ `ChirpFormContainer` + `ChirpForm`
  + Route: `/#/chirps/new`
  + State:`errors.chirpForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## UsersSearch
+ `UserSearchIndexContainer` + `UserSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `UserSearchIndexItem`
    + State: none (will be made with separate ajax)
