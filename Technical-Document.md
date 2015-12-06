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

  * `appConfig`
  * `comments`
  * `commentListType`
  * `commentsTotalNumber`
  * `currentPage`
  * `currentUser`: The user identity 
  * `searchText`: The search text the user has entered
  * `translations`


