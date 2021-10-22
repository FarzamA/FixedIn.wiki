# Sample State
```
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: 'Farzam',
        last_name: 'Ahmad',
        work: 'CEO of Getting it Done',
        location: 'Fayetteville, NY, United States',
        about: 'Grind till it's done.'
      },
      2: {
         id: 2,
        first_name: 'Farzam',
        last_name: 'The Second',
        work: 'CEO of Making Games',
        location: 'Fayetteville, NY, United States',
        about: 'Having fun every day!.'
      },
      26: {
        id: 26,
        first_name: 'Chris',
        last_name: 'Clarke',
        work: 'CEO of Interior Design',
        location: 'Fayetteville, NY, United States',
        about: 'Making only the best lights.'
      }
    },
    posts: {
      1: {
        id: 1,
        body: 'Getting things done is the only way to get ahead.',
        author_id: 1
      },
      2: {
        id: 2,
        body: 'I love to make games! All day every day!',
        author_id: 2
      },
      3: {
        id: 3,
        body: 'Music is the language of the spirit.',
        author_id: 26
      }
    },
    comments: {
      1: {
        id: 1,
        body: "How can I get things done?",
        author_id: 2,
        post_id: 1,
      },
      2: {
        id: 2,
        body: 'What's your favorite game?!',
        author_id: 1,
        post_id: 2,
      },
      3: {
        id: 3,
        body: 'I fully agree.',
        author_id: 2,
        post_id: 3,
      },
    },
    connections: {
      1: {
        id: 1,
        connector_id: 1,
        connectee_id: 2
      },
      2: {
        id: 2,
        connector_id: 2,
        connectee_id: 26
      },
      3: {
        id: 3,
        connector_id: 1,
        connectee_id: 26
      }
    },
    likes: {
      1: {
        id: 1,
        liker_id: 1,
        liked_id: 3
      },
      2: {
        id: 2,
        liker_id: 2,
        liked_id: 2
      },
      3: {
        id: 3,
        liker_id: 26,
        liked_id: 3
      }
    }
  },
  session: {
    currentUser: 1
  }, 
  ui: {
    modal: "createPost"
  },
  errors: {
    login: ["Couldn't find a FixedIn account associated with this email. Please try again."],
    posts: ["Please enter some content."]
  }
}
```