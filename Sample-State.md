# Sample State

## Based on MVP
```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "delicious food video",
        description: "showing delicious food",
        created_at: "2019-01-16",
        numLikes: 10,
        numDislikes: 2,
        url: "https:www//thiswillbethehostedurl.com/123456"
        uploaderId: 1,
        commentIds: [1]
      },
      2: {
        id: 2,
        title: "more delicious food video",
        description: "showing more delicious food",
        created_at: "2019-01-17",
        numLikes: 10,
        url: "https:www//thiswillbethehostedurl.com/654321"
        uploaderId: 5,
        commentIds: [2, 3, 4]
      },
      3: {
        id: 3,
       title: "most delicious food video",
        description: "showing the most delicious food",
        created_at: "2019-01-18",
        numLikes: 20,
        url: "https:www//thiswillbethehostedurl.com/888888"
        uploaderId: 17,
        commentIds: [5, 6, 7, 8, 9, 10]
      }
    },
    users: {
      11: {
        id: 11,
        username: "tc",
        uploadedVideoIds: [1, 2, 3],
        likedVideoIds: [1, 2, 3],
        authoredCommentIds: [1, 2, 3],
      },
      25: {
        id: 25,
        username: "chewy",
        uploadedVideoIds: [2],
        likedVideoIds: [2, 3],
        authoredCommentIds: [4, 6, 8, 10],
        imgUrl: "https://www.somewebsite.com/chewbacca.jpg"
      }
    }
    comments: {
      1: {
        id: 1,
        body: "that looks delicious!",
        created_at: "2019-01-16",
        numLikes: 5,
        numDislikes: 2,
        userId: 1,
        videoId: 1
      },
      4: {
        id: 4,
        body: "amazing!",
        created_at: "2019-01-16",
        numLikes: 20,
        numDislikes: 1,
        userId: 25,
        videoId: 2
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    commentForm: ["Comment body cannot be blank"],
    videoUploadForm: ["Video title and description cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
