# Sample State
```
javascript...
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Farzam',
                lastName: 'Ahmad',
                work: 'CEO of Getting it Done',
                location: 'Fayetteville, NY, United States',
                about: 'Grind till it\'s done.'
            },
            2: {
                id: 2,
                firstName: 'Farzam',
                lastName: 'The Second',
                work: 'CEO of Making Games',
                location: 'Fayetteville, NY, United States',
                about: 'Having fun every day!.'
            },
            26: {
                id: 26,
                firstName: 'Chris',
                lastName: 'Clarke',
                work: 'CEO of Interior Design',
                location: 'Fayetteville, NY, United States',
                about: 'Making only the best lights.'
            }
        }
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
          author_id: 1,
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
          author_id: 1,
          post_id: 3,
        },
      },
      education: {
           20: {
               id: 20,
               user_id: 1,
               school: "School of Cool", 
               degree: "Masters", 
               field: "Masters of Science in Coology", 
               start_year: "2010", 
               end_year: "2012", 
               gpa: 3.5,
               activities: null,
               description: null
              }, 
           23: {
               id: 23,
               user_id: 1,
               school: "Le Moyne College", 
               degree: "Bachelor", 
               field: "Chemistry", 
               start_year: "2014", 
               end_year: "2018", 
               gpa: 3.5,
               activities: "Volleyball",
               description: null
              }, 
        },
        experience : {
              5: {
                  user_id: 1,
                  title: "Barrista", 
                  company: "Starbucks", 
                  location: "Jacksonville, Florida",
                  start_date: "August 2014", 
                  end_date: "June 2016",
                  industry: "Food",
                  description: "I made all the drinks on the floor"
              }, 
              23: {
                  user_id: 1,
                  title: "Sales Representative", 
                  company: "Target", 
                  location: "Fayetteville, North Carolina",
                  start_date: "August 2017", 
                  end_date: "June 2020",
                  industry: "Sales",
                  description: null
              },   
        }
      connections: {
        1: {
          id: 1,
          connector_id: 1,
          connectee_id: 2
        },
        2: {
          id: 2,
          connector_id: 1,
          connectee_id: 26
        },
        3: {
          id: 3,
          connector_id: 2,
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
          liker_id: 1,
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