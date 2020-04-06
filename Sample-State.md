```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Art Supplies",
        description: "We need new easels for our artroom",
        about_students: "My students are primarily from low-income households",
        teacher_id: 101,
        goal: 500.00
      },
      2: {
        id: 2,
        title: "Computer Lab Update",
        description: "We need new laptops to replace old ones",
        about_students: "My students are primarily from low-income households",
        teacher_id: 201,
        goal: 1500.00
      }
    },
    teachers: {
      101: {
        id: 101,
        display_name: "Mr. Smith",

        authoredChirpIds: [1, 3],        
      },
      201: {
        id: 201,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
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