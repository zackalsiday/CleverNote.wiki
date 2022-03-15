```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'zakarya@gmail.com',
        username: 'zakaray'
      },
      2: {
        id: 2,
        email: 'Spencer@gmail.com',
        username: 'Spencer'
      }
    },
    notes: {
        1: {
           id: 1,
           title: 'Monday HW',
           body: 'complete problems 1-10',
           userId: 2,
           notebookId: 1
        },
       2: {
          id: 2,
          title: 'Groceries',
          body: 'chicken, fruits and cereal',
          userId: 1,
          notebookId: 2
        }
    },
   notebooks: { 
      1: {
         id: 1,
         title: 'School',
         userId: 1
      },
      2: {
         id: 2,
         title: 'Home Chores',
         userId: 2
      }
    },
   tags: {
     1: {
        id: 1,
        name: 'Do Today',
        userId: 1
      },
     2: {
        id: 2,
        name: 'Do this week',
        userId: 2
      }
    },
   noteTags: {
      1: {
         id: 1,
         tagId: 1,
         noteId: 1,
       },
      2: {
         id: 2,
         tagId: 2,
         noteId: 2
       }
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}