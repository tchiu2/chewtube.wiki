## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)

The following routes, defined in `App`, will render components below the `NavBar`

+ `/`
  + `GuideComponent`
  + `VideoIndex`
    + `VideoIndexItem`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/users/:userId`
  + `ProfileComponent`
+ `/videos/new`
  + `VideoForm`
+ `/videos/:videoId`
  + `VideoShowComponent`
  + `CommmentIndex`
    + `CommentForm`
    + `CommentIndexItem`
+ `/videos/:videosId/edit`
  + `VideoForm`
