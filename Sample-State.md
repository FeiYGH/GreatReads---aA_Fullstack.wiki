```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "fei",
        email: "fei@gmail.com",
        password_digest: "3423marshmellow",
        session_token: "32123testsession",
        created_at: March 15, 2020,
        updated_at: March 20, 2020
      },
      2: {
        id: 2,
        username: "Lion",
        email: "lion@gmail.com",
        password_digest: "3423lion",
        session_token: "32123liontestsession",
        created_at: March 5, 2020,
        updated_at: March 10, 2020
      },
    },
     books: {
      7: {
        id: 7,
        title: "The Lion, the Witch, and the Wardrobe",
        author: "C.S. Lewis",
        description: "Book about adventures of four siblings",
        created_at: March 15, 2020,
        updated_at: March 20, 2020,
        ave_rating: 4.5,
        total_reviews: 100,
        num_pages: 234,
        ISBN: 2343423434,
        updated_at: March 10, 2020,
        publisher: "Harlequin Books",
        pub_date: "March 20, 1980"
      },
    },
    bookShelves: {
      1: {
        id: 1,
        title: "feiFaves",
        user_id: 1     
      },
      2: {
        id: 2,
        title: "onHotList",
        user_id: 1     
      }
    },
    reviews: {
      11: {
        id: 11,
        title: "great read",
        description: "this was the most awesome book ever", 
        rating: 4,
        user_id: 1,
        created_at: March 15, 2020,
        spoiler: false,
        book_id: 7     
      },
      12: {
        id: 12,
        title: "bad read",
        description: "this was a sad, bad book, careful this book has spoilers", 
        rating: 2,
        user_id: 1,
        created_at: March 16, 2020,
        spoiler: true,
        book_id: 11  //don't have book with this id right now     
      },
    },
    comments: {
      1: {
        id: 1,
        comment: "That was a very thoughtful review",
        created_at: "March 17,2020",
        user_id: 2,
        review_id: 11   
        updated_at: ""     
      },
    },
    likes: {
      1: {
        id: 1    
      },
      2: {
        id: 2 
      }
    }, 
    ratings: {
      1: {
        id: 1,
        rating: 1,     
      },
      2: {
        id: 2,
        rating: 2
      },
      3: {
        id: 3,
        rating: 3
      },
      4: {
        id: 4,
        rating: 4
      },
      5: {
        id: 5,
        rating: 5
      },
    }, 
    genres: {
      1: {
        id: 1,
        genre_name: "fiction",     
      },
      2: {
        id: 2,
        genre_name: "nonfiction"
      },
    }
    genreOfBooks: {
      1: {
        genre_id: 1,
        book_id: 7,     
      },
    }
    bookReviews: {
      1: {
        user_id: 1,
        book_id: 7,
        review_id: 11     
      },
      2: {
        user_id: 2,
        book_id: 7,
        review_id: 12     
      }
    }, 
    reviewLikes: {
      1: {
        user_id: 1,
        book_id: 7,
        review_id: 11,
        likes_id: 1        
      },
    },
    bookRatings: {
      1: {
        user_id: 1,
        book_id: 7,
        ratings_id: 3     
      }
    }, 
    statusJoinsTable: {
      1: {
        user_id: 1,
        book_id: 7,
        status_id: 1     
      },
      2: {
        user_id: 2,
        book_id: 8,
        status_id: 1     
      }
    }, 
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}```