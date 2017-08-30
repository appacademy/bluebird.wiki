# Sample State

```js
{
  chirps: {
    1: {
      id: 1,
      body: "bluebirds like blueberries",
      author_id: 23,
      likes: 12,
      current_user_likes: false
    },
    2: {
      id: 2,
      body: "bluebirds also like blueberry jam",
      author_id: 25,
      likes: 45,
      current_user_likes: true
    }
  },
  users: { // make sure not to include all of a bird's info! Other birds definitely don't need to know email, session_token, etc.
    23: {
      id: 23,
      username: "blue_parrot",
      img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Anodorhynchus-Bird-Parrot-Hyazinth-ara-Blauaras-406776.jpg"
    },
    25: {
      id: 25,
      username: "blue_finch",
      img_url: "https://upload.wikimedia.org/wikipedia/commons/thumb/8/88/Blue-capped_Cordon-bleu_RWD.jpg/800px-Blue-capped_Cordon-bleu_RWD.jpg"
    },
  },
  session: {
    currentUser: {
      id: 57,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```