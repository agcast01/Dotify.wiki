# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying popular playlists.
      * So that I can easily log out to keep my information secure.

## Songs

### Create Songs

* As a logged in user, I want to be able to post new songs.
  * When I'm on the `/new-song` page:
    * I can write and submit a new song.
      * So that I can share my songs with my friends.

### Viewing Songs

* As a logged in _or_ logged out user, I want to be able to view a selection of the most popular songs.
  * When I'm on the `/songs` page:
    * I can view the ten most popular songs.
      * So that I can listen to songs.

* As a logged in _or_ logged out user, I want to be able to view a specific song and its associated artist and album.
  * When I'm on the `/songs/:id` page:
    * I can listen to the song, as well as see the associated artist and album.
      * So that I can read and see the details of the specific song I am looking at.

### Updating Songs

* As a logged in user, I want to be able to edit my song by clicking an Edit button associated with the song anywhere that song appears.
  * When I'm on the `/songs`, `/songs/:id`, or `/users/:id/songs` pages:
    * I can click "Edit" to make permanent changes to songs I have posted.
      * So that I can fix any errors I make in my songs.

### Deleting Songs

* As a logged in user, I want to be able to delete my songs by clicking a Delete button associated with the song anywhere that song appears.
  * When I'm on the `/songs`, `/songs/:id`, or `/users/:id/songs` pages:
    * I can click "Delete" to permanently delete a song I have posted.
      * So that when I realize I used the wrong file I can change it to the correct file.

## Playlists

### Create Playlists

* As a logged in user, I want to be able to post new songs.
  * When I'm on the `/new-playlist` page:
    * I can write and submit a new playlist.
      * So that I can share my playlists with my friends.

### Viewing Playlists

* As a logged in _or_ logged out user, I want to be able to view a selection of the most popular playlists.
  * When I'm on the `/playlists` page:
    * I can view the ten most popular playlists.
      * So that I can listen to playlists.

* As a logged in _or_ logged out user, I want to be able to view a specific playlist and its associated songs.
  * When I'm on the `/playlists/:id` page:
    * I can listen to the playlist, as well as see the associated songs.
      * So that I can read and see the details of the specific playlist I am looking at.

### Updating Playlists

* As a logged in user, I want to be able to edit my album by clicking an Edit button associated with the playlist anywhere that playlist appears.
  * When I'm on the `/playlists`, `/playlists/:id`, or `/users/:id/playlists` pages:
    * I can click "Edit" to make permanent changes to albums I have posted.
      * So that I can fix any errors I make in my playlists.

### Deleting Playlists

* As a logged in user, I want to be able to delete my albums by clicking a Delete button associated with the song anywhere that album appears.
  * When I'm on the `/playlists`, `/playlists/:id`, or `/users/:id/playlists` pages:
    * I can click "Delete" to permanently delete an playlist I have created.
      * So that when I realize I used the wrong songs or title I can change it to the correct songs or title.