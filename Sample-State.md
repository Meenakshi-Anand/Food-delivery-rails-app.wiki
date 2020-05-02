```javascript
{
 entities: {
    posts: {
      1: {
        id: 1,
        body: "blue rabbit is cool",
        authorId: 11,
        wallId:1,
        commentIds:[1,2]
      },
      2: {
        id: 2,
        body: "i like the color pink",
        authorId: 1,
        wallId:1,
      },
      3: {
        id: 3,
        body: "yellow yellow!",
        authorId: 4,
        wallId:1,
      },
    },
    comments: {
      1: {
        id: 1,
        authorId: 2,
        postId: 1,
        body: "yes yes !!"
      },
      2: {
        id: 2,
        authorId: 3,
        postId: 1,
        body: "I love it too !!"
      }
    },
    users: {
      1: {
        id: 1,
        fname: "pink",
        lname: "flamingo",
        email: "pinkFlamingo@123.com",
        profileImageUrl:"https://www.gettyimages.com/photos/flamingo", 
        friendIds: [2,3,4]
      },
     2: {
        id: 2,
        fname: "blue",
        lname: "rabbit",
        email: "blueRabbit@123.com",
        profileImageUrl:"https://www.gettyimages.com/photos/rabbit", 
        friendIds: [1,3,4]
      },
     3: {
        id: 3,
        fname: "green",
        lname: "frog",
        email: "greenFrog@123.com",
        profileImageUrl:"https://www.gettyimages.com/photos/frog", 
        friendIds: [1,2,4]
      },
     4: {
        id: 4,
        fname: "yellow",
        lname: "duck",
        email: "yellowDuck@123.com",
        profileImageUrl:"https://www.gettyimages.com/photos/yellowDuck", 
        friendIds: [1,2,3]
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid Credentials"],
  },
  session: { currentUserId: 1 }
}
```