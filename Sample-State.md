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
        imageUrl: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37547981_1739750712786802_8749961628885188608_n.jpg?_nc_cat=0&oh=238b3853efbf97d0a0fadaaf90adbb21&oe=5C01693B",
        authorId: 1,
      },
      2: {
        id: 2,
        image_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37500343_1738714979557042_3190035544050499584_n.jpg?_nc_cat=0&oh=ffec3058b9dcdd592b91da126f38f702&oe=5C11AA43",
        authorId: 1
      },
      3: {
        id: 3,
        imageUrl: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/32072740_1643877782374096_3481240352558415872_n.jpg?_nc_cat=0&oh=c351cf69585bb54eb9387443bc930cd4&oe=5BD0A720",
        authorId: 11
      }
    },
      4: {
        id: 4,
        imageUrl: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/32072740_1643877782374096_3481240352558415872_n.jpg?_nc_cat=0&oh=c351cf69585bb54eb9387443bc930cd4&oe=5BD0A720", 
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