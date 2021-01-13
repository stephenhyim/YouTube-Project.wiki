```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "video title1"
        description: "video description1",
        userId: 11,
        userImgUrl: "www.image.com"
      },
      2: {
        id: 2,
        title: "video title2"
        description: "video description2",
        userId: 11,
        userImgUrl: "www.image.com"
      },
      3: {
        id: 3,
        title: "video title3"
        description: "video description3",
        userId: 11,
        userImgUrl: "www.image.com"
      }
    },
    users: {
      11: {
        id: 11,
        email: "something@gmail.com",
        passwordDigest: "password",
        sessionToken: "session_token"       
      },
      25: {
        id: 25,
        email: "anotheremail@gmail.com",
        passwordDigest: "password",
        sessionToken: "session_token"  
      }
    },
    comments: {
      11: {
        id: 11,
        body: "some text",
        parentCommentID: "password",
        sessionToken: "session_token"       
      },
      25: {
        id: 25,
        email: "anotheremail@gmail.com",
        passwordDigest: "password",
        sessionToken: "session_token"  
      }
    },
    videoLikes: {
      1: {
        id: 1,
        userId: 3,
        videoId: 4,      
      },
      2: {
        id: 2,
        userId: 4,
        videoId: 5,      
      }
    },
    commentLikes: {
      1: {
        id: 1,
        userId: 3,
        videoId: 4,      
      },
      2: {
        id: 2,
        userId: 4,
        videoId: 5,      
      }
    }
  },
  ui: {
    loading: true/false, // while uploading video
    modal: true/false // upload video popup?
  },
  errors: {
    login: ["Incorrect username/password combination", "Password must be at least 6 characters", "Email has been taken"],
    videoForm: ["Title/Description cannot be blank", "Video file too large"],
  },
  session: { currentUserId: 25 }
}
```