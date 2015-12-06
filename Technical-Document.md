## Component structure

The component hierarchy on the index page: 

* App
  * Header
    * SignIn
      * LoginButton
      * LoginModal
    * SignUp
      * RegisterButton
      * RegisterModal
    * UpdateUser
      * UserUpdateButton
      * UserUpdateModal
    * SignOutButton
  * CommentBox
    * CommentList
      * Comment
    * CommentStatistics
    * CommentForm
  * SearchBar
  * Footer

The state on the index page:

  * `searchText`: The search text the user has entered
  * `currentUser`: The user identity 
  * `commentsData`: All the comments to be displayed, and statistics information.
  * `appConfig`
  * `translations`
  * `commentsTotalNumber`
  * `currentPage`
  * `commentsDataType`:  1: Default list. 2: Search Result list
  * `comments`