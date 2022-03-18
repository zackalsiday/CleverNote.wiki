### Frontend Routes

# Logged out
+ `/`
  + `Splash`
    + `logIn`
      + `loginForm/signupForm`
    + `signUp`
      + `loginForm/signupForm`
# Logged in 
+ `/notebooks` 
   + `noteBookForm`
     + create/edit/delete
   + `noteBookIndex` 
     + show all notebooks 
+ `/notebooks/:notebookId` 
   + `noteBookShow`
+ `/notes`
   + `notesIndex`
   + create/edit/delete
+ `/notes/:note_id`
   + `notesItem`
+ `/notebooks/:notebookId/:noteId`
   + `notesItem`
