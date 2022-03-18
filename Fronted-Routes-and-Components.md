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
   + Show all notes
   + create/edit/delete
+ `/notes/:note_id`
   + can edit the note.
+ `/notebooks/:notebookId/:noteId`
+ `/notes/:tagId`
   + show all the notes with similar tag
+ `/notebooks/:notebookId/notes/:tagId`