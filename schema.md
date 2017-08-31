# Schema

## `users`
```
id:integer
username:string
email:string
img_url:string
session_token:string
password_digest:string
```
Indices:
+ `:email, unique: true`
+ `:session_token, unique: true`
+ `:username`

## `chirps`
```
id:integer
body:string
author_id:integer
```

Indices:
+ `:author_id`

## `likes`
```
id:integer
user_id:integer
chirp_id:integer
```

Indices:
+ `:chirp_id`
+ `:user_id`
+ `[:chirp_id, :user_id], unique: true`