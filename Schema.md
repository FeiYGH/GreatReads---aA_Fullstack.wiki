# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### Associations
1. has_many followers, reviews, bookshelves, books
Note: 
* joins table for user_followers? (user_id, user_id)
* add joins table for user_books (user_id, book_id)
* add joins table for book_reviews (user_id, book_id, review_id) 
* add joins table for review_comments (review_id, comment_id) 
* add joins table for user_bookshelves (bookshelf_id, book_id, user_id)

# Reviews
| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| title       | string    | not null                     |
| description | string    | not null                     |
| rating      | integer   | not null                     |
| status      | string    | not null, inclusion          |
| user_id     | integer   | not null, unique per book_id |
| created_at  | datetime  | not null                     |
| spoiler     | boolean   | not null                     |
|             |           |                              |
| book_id     | integer   | not null                     |

* index on user_id, scope: book_id, unique: true
* status, inclusion in array['Currently Reading', "Want to Read', 'Add Shelf']

### Associations
1. has_many comments, likes, genres, references(book_id)
* add a joins table for review_comments (comment_id, review_id, user_id)
* add a joins table review_likes (review_id, likes_id, user_id)


# Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| comment     | string    | not null              |
| created_at  | datetime  | not null              |
| user_id     | integer   | not null              |
| review_id   | integer   | not null              |
| updated_at  | datetime  | not null              |



# Books
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| title         | string    | not null                  |
| author        | string    | not null                  |
| description   | string    | not null                  |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |
| total_ratings | integer   | not null                  |
| ave_rating    | integer   | not null                  |
| total_reviews | integer   | not null                  |
| num_pages     | integer   |                           |
| ISBN          | integer   | not null, indexed, unique |
| publisher     | string    | not null                  |
| pub_date      | string    | not null                  |
| times_read    | integer   |                           | may not do this one

* index on ISBN, unique: true

### Associations
1. has_many ratings, reviews, genres
2. has_one status per user_id (I'm not sure how to write this in table)
* add a joins table for book genres(book_id, genre_id)
* add a joins table for references (book_id, book_id) ?? 



#Bookshelves
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | integer   | not null, primary key                 |
| title       | string    | not null, indexed, unique per user_id |
| user_id     | integer   | not null                              |

* index on title, unique within scope of user_id

### Associations
1. has_many books
2. has_one user


#Genres
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| genre_name  | string    | not null, indexed, unique |
| book_id     | integer   | not null                  |

*index of genre_name, unique: true


### Associations
1. has_many books

