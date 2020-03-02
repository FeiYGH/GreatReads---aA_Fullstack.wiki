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
* /genres
     * AllBooksIndex
          * BooksIndexGenre
               * BookItem
* /genres/:genreId (since I nested it above, don't know if I need both)
     * BooksIndexGenre
* /review
     * ReviewsIndex
          * ReviewIndexItems
* /users/:userId
     * ProfileComponent
     * ReviewsIndex
          * ReviewIndexItem
* /book/:bookId
     * BookItem

* /review/new
     * ReviewForm
* /review/:reviewId
     * ReviewItemContainer
* /review/:reviewId/edit
     * ReviewForm
* /review/reviewId/comment
     * commentItemContainer
* /review/reviewId/comment/new
     * commentFormContainer
* /review/reviewId/comment/edit
     * commentFormContainer
