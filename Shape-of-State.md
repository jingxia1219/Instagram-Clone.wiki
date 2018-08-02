```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jin_1219",
        bio: "Software Engineer, traveller, skateboarder",
        avatar_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37619965_1739752206119986_3752177635598270464_n.jpg?_nc_cat=0&oh=58f7b931449616f943a1fcff68d88e9b&oe=5BCB3B84",
        email:"jingxia1219@berkeley.edu",
      },
      2: {
        id: 2,
        username: "Selena Gomez",
        bio: "American singer, actress, and producer."
        avatar_url: "http://www.gstatic.com/tv/thumb/persons/506666/506666_v9_ba.jpg"
        email:"selenagomez@gmail.com"
      }
    }
  },
    posts: {
      1: {
        id: 1,
        image_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37547981_1739750712786802_8749961628885188608_n.jpg?_nc_cat=0&oh=238b3853efbf97d0a0fadaaf90adbb21&oe=5C01693B",
        author_id: 1,
      },
      2: {
        id: 2,
        image_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37500343_1738714979557042_3190035544050499584_n.jpg?_nc_cat=0&oh=ffec3058b9dcdd592b91da126f38f702&oe=5C11AA43",
        author_id: 1
      },
      3: {
        id: 3,
        image_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/32072740_1643877782374096_3481240352558415872_n.jpg?_nc_cat=0&oh=c351cf69585bb54eb9387443bc930cd4&oe=5BD0A720",
        author_id: 11
      }
    },
      4: {
        id: 4,
        image_url: "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/32072740_1643877782374096_3481240352558415872_n.jpg?_nc_cat=0&oh=c351cf69585bb54eb9387443bc930cd4&oe=5BD0A720", 
        author_id: 1
      }
    },
    likes: {
      1: {
        id: 1,
        post_id: 1,
        user_id: 2
      },
      2: {
        id: 2,
        post_id: 2,
        user_id: 2
      }
    },
  ui: {
    loading: true/false
  },
  comments:{
    1: {
      id:1,
      author_id:2,
      post_id:1,
      body: "Nice pic!"
       },
    2: {
      id:2,
      author_id:2,
      post_id:1,
      body: "Looks great!"
       }
  },
  followers: {
     1: {
       id:1,
       followee_id:2
        },
     2: {
        id:2,
        followee_id:1
        }
  },
   followees:{ 
     1:{
       id:1,
       follower_id:2
       },
     2:{
       id:2,
       follower_id:1
       }  
  },
  followings:{
     1:{
       id:1,
       follower_id:1,
       followee_id:2
       },
     2:{
       id:2,
       follower_id:2,
       followee_id:1
       }
  }
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}