# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
      * `Searchbar`
    * (main component goes here)

The follow routes, defined in `App`, will render components below `NavBar`.
* `/`
  * `Splash`
    * `LoginForm`
    * `SignupForm`
  * `Newsfeed`
    * `PostForm` - appears in a modal
    * `PostsIndex`
      * `PostsIndexItem`
        *  `PostEditForm` - appears in a modal
        *  `CommentsIndex`
           *  `CommentsIndexItem`
           *  `EditCommentForm`
        *  `CommentForm`
     * `Shortcuts` - left nav bar
        * `Footer`
     * `OnlineFriends` - right nav bar
* `/users/:userId`
  * `ProfileComponent`
  * `Details`
    * `Intro`
      *  `EditDetailsForm` - appears in a modal
    * `Photos`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `LifeEvents`
    * `Footer`
  * `PostForm` - appears in a modal
  * `PostsIndex`
    * `PostsIndexItem`
      *  `PostEditForm` - appears in a modal
      *  `CommentsIndex`
         *  `CommentsIndexItem`
         *  `EditCommentForm`
      *  `CommentForm`
* `/posts/:postId`
  * `PostIndexItem`
    *  `CommentsIndex`
       *  `CommentsIndexItem`
       *  `EditCommentForm`
    *  `CommentForm`
* `/friends`
  * `FriendsIndex`
    * `FriendsIndexItem`
* `/friend_requests`
  *  `FriendRequestsIndex`
     *  `FriendRequestsIndexItem`
