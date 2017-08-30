# React Component Hierarchy

## General
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage` (all other Components are rendered inside here)
    + `Footer`

## Chirps
+ `ChirpIndexContainer` / `ProfileIndexContainer`
  + `ChirpIndex`
    + `ChirpIndexItem`
+ `ChirpShowContainer`
  + `ChirpShow`
+ `ChirpFormContainer`
  + `ChirpForm`

## Session
+ `SessionFormContainer`
  + `SessionForm`

## UsersSearch
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`