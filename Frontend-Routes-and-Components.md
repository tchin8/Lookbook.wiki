# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
      * `Searchbar`
    * (main component goes here)
The follow routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `SessionForm`
* `/signup`
  * `SessionForm`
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
      *  `CommentsIndex`
        *  `CommentsIndexItem`
      *  `CommentForm`
* `/newsfeed`
  * `PostForm` - appears in a modal
  * `PostsIndex`
    * `PostsIndexItem`
      *  `CommentsIndex`
         *  `CommentsIndexItem`
      *  `CommentForm`
  * `Shortcuts` - left nav bar
    * `Footer`
  * `OnlineFriends` - right nav bar
* `/posts/:postId`
  * `PostShow`
    *  `CommentsIndex`
       *  `CommentsIndexItem`
    *  `CommentForm`
* `/friends`
  * `FriendsIndex`
    * `FriendsIndexItem`
* `/friend_requests`
  *  `FriendRequestsIndex`
     *  `FriendRequestsIndexItem`
