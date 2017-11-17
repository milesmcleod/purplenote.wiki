ROUTES

  Front

  /signup ('/' should redirect here if !logged in)
  /login
  /home ('/' should redirect here if logged in)
  /home#n=:noteId
  /home#b=:noteBookId
  /home#x=:searchQuery

  API

  GET /api/user -returns user info and all associated entities
  POST /api/users -signup

  POST /api/session -login
  DELETE /api/session -logout

  POST /api/notes -create new note
  PATCH /api/notes -edit note
  DELETE /api/notes -delete note

  POST /api/notebooks -create new notebook
  PATCH /api/notebooks -edit notebook
  DELETE /api/notebooks -delete notebook

  POST /api/tags -create new tag
  PATCH /api/tags -edit tag
  DELETE /api/tags -delete tag

  POST /api/shortcuts -create new shortcut
  PATCH /api/shortcuts -edit shortcut
  DELETE /api/shortcuts -delete shortcut
