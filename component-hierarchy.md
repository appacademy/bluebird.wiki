# React Component Hierarchy

## General
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage` (all other Components are rendered inside here)
    + `Footer`

## Chirps
+ `ChirpsIndexContainer` / `ProfileIndexContainer`
  + `ChirpsIndex`
    + `ChirpsIndexItem`
+ `ChirpsShowContainer`
  + `ChirpsShow`
+ `ChirpsFormContainer`
  + `ChirpsForm`

## Session
+ `SessionFormContainer`
  + `SessionForm`

## Users
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`