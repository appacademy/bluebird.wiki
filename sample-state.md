# Sample State

```js
{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11
      }
    },
    likes: {
      1: {
        id: 1,
        chirpId: 2,
        userId: 11
      },
      2: {
        id: 2,
        chirpId: 1,
        userId: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        chirpIds: [1, 3]
        imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        chirpIds: [2]
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```