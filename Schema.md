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
1. has_many followers, reviews, bookshelves, books, comments.

2. Note: 
* joins table for user_followers (user_id, user_id), don't think I need joins table
* add joins table for user_books (user_id, book_id), don't think I need joins table 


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

# Bookshelves (Tags)
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | integer   | not null, primary key                 |
| title       | string    | not null, indexed, unique per user_id |
| user_id     | integer   | not null                              |

* index on title, unique within scope of user_id,

### Associations
1. has_many books
2. belongs_to user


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


# Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| comment     | string    | not null              |
| created_at  | datetime  | not null              |
| user_id     | integer   | not null              |
| review_id   | integer   | not null              |
| updated_at  | datetime  | not null              |


# Likes table
| column name | data type  | details               |
|-------------|------------|----------             |
| id          | integer    | not null, primary key |


# Ratings Table
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| id          | integer    | not null, primary key             |
| rating      | integer    | not null, inclusion               |

* rating, inclusion in array[1,2,3,4,5]

# Genres Table (different genres already set when users are not logged in)
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| genre_name  | string    | not null, indexed, unique |

*index of genre_name, unique: true

# Genres_of_Books Joins Table (each book, multiple genres and each genre, multiple books)
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| genre_id    | integer   | not null                  |
| book_id     | integer   | not null                  |


# Book Reviews Joins Table
| column name | data type  | details  |
|-------------|------------|----------|
| user_id     | integer    | not null |
| book_id     | integer    | not null |
| review_id   | integer    | not null |


# Review_Likes joins table
| column name | data type  | details  |
|-------------|------------|----------|
| user_id     | integer    | not null |
| book_id     | integer    | not null |
| review_id   | integer    | not null |
| likes_id    | integer    | not null |


# Book Ratings Joins Table
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| user_id     | integer    | not null                          |
| book_id     | integer    | not null, unique, scope:user_id    |
| rating_id   | integer    | not null                          |

* index on user_id, within scope of user_id, book_id must be unique 


# Status joins table, probably will take out this one. Users can have many books, each book they can put a status
| column name | data type  | details                           |
|-------------|------------|-----------------------------------|
| user_id     | integer    | not null                          |
| book_id     | integer    | not null, unique in scope of user |
| status      | string     | not null, inclusion               |

* index on book_id, scope: user_id, unique: true
* status, inclusion in array['Currently Reading', "Want to Read', 'Read']

### Associations
1. belongs to user (one per book) 
