# Schema

## `users`
```
id:integer
username:string
email:string
```

## `chirps`
```
id:integer
body:string
author_id:integer
```

## `likes`
```
id:integer
user_id:integer
chirp_id:integer
```