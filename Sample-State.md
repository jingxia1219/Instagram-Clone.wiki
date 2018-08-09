```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jin_1219",
        bio: "Software Engineer, traveller, skateboarder",
        email:"jingxia1219@berkeley.edu",
      },
      2: {
        id: 2,
        username: "Selena Gomez",
        bio: "American singer, actress, and producer."
        email:"selenagomez@gmail.com"
      }
    },
     posts: {
      1: {
        id: 1,
        description: 'beautiful',
        authorId: 1,
      },
      2: {
        id: 2,
        authorId: 1,
        description: 'beautiful',
      },
      3: {
        id: 3,
        authorId: 11
      }
    },
      4: {
        id: 4,
        authorId: 1
      }
    },
    likes: {
      1: {
        id: 1,
        postId: 1,
        userId: 2
      },
      2: {
        id: 2,
        postId: 2,
        userId: 2
      }
    },
    comments:{
    1: {
      id:1,
      authorId:2,
      postId:1,
      body: "Nice pic!"
       },
    2: {
      id:2,
      authorId:2,
      postId:1,
      body: "Looks great!"
       }
  },
  followings:{
     1:{
       id:1,
       followerId:1,
       followeeId:2
       },
     2:{
       id:2,
       followerId:2,
       followeeId:1
       }
     }
  },

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    post: ["description can't be empty"]
  },
  session: { currentUserId: 1 }
}