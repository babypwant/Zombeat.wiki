- Users

  - Sign Up

  - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    - When I'm on the /signup page:
    - I would like to be able to enter a username, email, and password on a form centered on the page.
    - I would like the website to log me in upon successful completion of the sign-up form.
    - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - I would like the website to provide me information about validation errors.
    - So that I can try again with new inputs.

  - Log in

  - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form

    - /login page:
    - I would like to be able to enter my email and password on a form.
    - I would like the website to log me in upon successful completion of the sign-up form.

    - with invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill the forms I entered valid data into.

  - Demo User

  - As an unregistered and unauthorized user, I would like an easy to find and clear button on the /login pages to allow me to visit the site as a guest without signing up or logging in.

    - When I'm on the /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

  - Log out
  - As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
    - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent tasks and lists.
      - So that I can easily log out to keep my information secure.

---

  - Create Playlist

  - As a logged-in user, I want to be able to create a new playlist.

    - When I'm on the /new/playlist page:
     - A logged-in user can create a new playlist by filling out a form.

  - Displaying Playlist
    - When I'm on the /user/playlist/id page:
     - A logged-in user view songs in their playlist or delete them.


  - Updating & Deleting Playlists
    - When I'm on the /dashboard/user/id page:
     - A logged-in user can view all your playlists and click an edit button next to them to update the name or a delete button to delete the playlist entirely.

- Sleep timer

  - Create A sleep timer

  - As a logged-in user, I want to be able to create a new sleep mode timer.

    - When I'm on the /new/sleep/id page:
      - I can create a new sleep timer with a form displayed on the page.
      - You can add various playlists to your sleep timer and choose how long you'd like for it to last or when to stop playing music.

  - Displaying Sleep timer

  - As a logged-in or logged-out user, I want to be able to view all my sleep timers as well as how long they last or what sleep criteria are set to them.

    - When I'm on the /dashboard/user/id:
      - A logged-in user can view all the sleep timers and all its associtated sleep criteria.

  - Updating Sleep timer
    - When I'm on the /edit/sleep/id:
      - As a logged in user, I want to be able to edit my sleep timers criteria.


  - Deleting Sleep timer

  - As a logged in user, I want to be able to delete my sleep timers by clicking a Delete button associated with the sleep timer anywhere that sleep timer appears.
    - When I'm on the /dashboard or /edit/sleep:
    - I can click "Delete" to permanently sleep timers.

  - Demo Button

    - As a demo user, I want to have full access to the functionalities to demo test.
      - When I'm on the appropriate route:
        - I want to be able to:
          - create playlists
          - create sleep timers
          - delete playlists and sleep timers
          - search through playlists
          - filter the song results results
