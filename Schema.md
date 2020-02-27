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
1. has_many followers, reviews, bookshelves, books, comments
Note: 
* joins table for user_followers (user_id, user_id), don't think I need joins table
* add joins table for user_books (user_id, book_id), don't think I need joins table 

# Book Reviews Joins Table
| column name | data type  | details  |
|-------------|------------|----------|
| user_id     | integer    | not null |
| book_id     | integer    | not null |
| review_id   | integer    | not null |


# Reviews
| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| title       | string    | not null                     |
| description | string    | not null                     |
| rating      | integer   | not null                     |
| user_id     | integer   | not null, unique per book_id |
| created_at  | datetime  | not null                     |
| spoiler     | boolean   | not null                     |
| book_id     | integer   | not null                     |

### Associations
1. has_many comments, likes
* add a joins table for review_comments (comment_id, review_id, user_id) ** think I don't need joins table for this, Julia please verify 
* add a joins table review_likes (review_id, likes_id, user_id)

#Review_likes joins table
| column name | data type  | details  |
|-------------|------------|----------|
| user_id     | integer    | not null |
| book_id     | integer    | not null |
| review_id   | integer    | not null |
| likes_id    | integer    | not null |


#Status joins table, probably will take out this one. Users can have many books, each book they can put a status
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| user_id     | integer    | not null                          |
| book_id     | integer    | not null, unique in scope of user |
| status      | string     | not null, inclusion               |

* index on book_id, scope: user_id, unique: true
* status, inclusion in array['Currently Reading', "Want to Read', 'Read']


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

* index on ISBN, unique: true

### Associations
1. has_many ratings, reviews, genres
2. has_one status per user_id (I'm not sure how to write this in table)
* add a joins table for book genres(book_id, genre_id)

Ratings Table
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| id          | integer    | not null, primary key             |
| rating      | integer    | not null, inclusion               |

* rating, inclusion in array[1,2,3,4,5]


Book Ratings Joins Table
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| user_id     | integer    | not null                          |
| book_id     | integer    | not null, unique,scope:user_id    |
| rating      | integer    | not null                          |

* index on user_id, book_id must be unique 

#Bookshelves (Tags)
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

