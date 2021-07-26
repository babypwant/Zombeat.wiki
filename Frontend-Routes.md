- User-facing routes

  - /login

    - Log in page (This page displays a log in form).
      - `GET /login`
      - `POST /login`

  - /signup

    - Sing up page (This page displays a signup form).
      - `GET /signup`
      - `POST /signup`

  - /

    - This will show a splash screen and give the user an option of logging in, signing up, or trying a demo user first.
      - `GET /`


  - /dashboard
    - This page acts as the user's home page that will display playlists as well as a music player to play individual songs.
      - `GET /dashboard/:id`


  - /playlists

    - This page displays all playlists that the user has created.
      - `GET /playlists`
      - `POST /playlists`


  - /artists/:name

    - This page displays artists' pages with associated songs.
      - `GET /artists/:name`
      - `PUT/PATCH /playlists/:id`


  - /sleep/:id

    - This page displays a sleep timer as well as associated data.
      - `GET /sleep/:id`
      - `PUT/PATCH /sleep/:id`
      - `DELETE /sleep/:id`

