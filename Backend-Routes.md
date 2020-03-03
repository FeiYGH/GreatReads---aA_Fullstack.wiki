## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
     * GET /api/users/:userId = returns the user information of displayed reviews and for the User Search feature
     * POST /api/users = sign up

### session
     * POST /api/session - log in
     * DELETE /api/session = log out

## books
     * GET /api/books - returns all the books
     * GET /api/books/:bookId - return an individual book with their reviews 

## reviews
     * GET /api/reviews - returns relevant reviews (filtered by data/params)
     * GET /api/reviews/:id - returns review
     * POST /api/books/:bookId/review - creates a review
          * must have access to which book user will review. Other paths, reviews will be on book show page, can grab bookID from there.
     * PATCH /api/reviews/:id - edits a review
     * DELETE /api/reviews/:id - remove a review

## likes 
     * POST /api/reviews/:reviewId/likes - likes a review
     * DELETE /api/reviews/:reviewId/likes - unlike a review

## comment
     * GET /api/reviews/:reviewId/comments - returns relevant comment (filtered by data/params)
     * GET /api/reviews/:reviewId/comments/:commentId - returns comment
     * POST /api/reviews/:reviewId/comments - creates a comment
     * PATCH /api/reviews/:reviewId/comments/:commentId - edits a comment
     * DELETE /api/reviews/:reviewId/comments/:commentId - remove a comment
