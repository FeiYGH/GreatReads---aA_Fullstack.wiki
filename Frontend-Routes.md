Our components are organized as follows:

* Root
     * App
          * NavBar
          * (main component goes here)
          * Footer

The following routes, defined in App, will render components between NavBar and Footer
* / 
     * Splash
* /login
     * SessionForm
* /signup
     * SessionForm
* /review
     * ReviewsIndex
          * ReviewIndexItems

* /book/:bookId
     * BookItem
* /book/:bookId/review/new
     * ReviewForm
     * So I can pull bookId from ownProps

* /review/:reviewId
     * ShowReviewItemContainer
* /review/:reviewId/edit
     * EditReviewFormContainer
NB: make sure somewhere able to access bookId
* /review/:reviewId/comment
     * commentItemContainer
* /review/:reviewId/comment/new
     * commentFormContainer
* /review/:reviewId/comment/edit
     * commentFormContainer

Could have a books home page with all the books on it
Later, can add: 
* /users/:userId
     * ProfileComponent
     * ReviewsIndex
          * ReviewIndexItem
* /genres
     * AllBooksIndex
          * BooksIndexGenre
               * BookItem
* /genres/:genreId (since I nested it above, don't know if I need both)
     * BooksIndexGenre