# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form 
      with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup 
  and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter 
          credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page displaying recently reviewed albums.
        - So that I can easily log out to keep my information secure.

## Album Reviews

### Create Album Reviews

- As a logged in, I want to be able to post album reviews.
  - When I'm on the /albums/:albumId page:
    - I can write and submit a new review.
      - So that I can share my thoughts with others.

### Viewing Album Reviews

- As a logged in or logged out user, I want to be able to view the most recent reviews of a particular album.
  - When I'm on the /albums/:albumId page:
    - I can view the five most recently posted album reviews
      - So that I can read and interact with the thoughts of my peers.

### Updating Song Reviews

- As a logged in user, I want to be able to edit a review I've created.
  - When I'm on the /albums/:albumId page:
    - I can click "Edit" to make a permanent change to my album reviews that I posted.
      - So that I can fix any errors I made in my review I wrote.

### Delete Album Reviews

- As a logged in user, I want to be able to delete a review I've created.
  - When I'm on the /albums/:albumId page:
    - I can click "DELETE" to get rid of my album review that I posted.
      - So that I can destroy my album review I posted.

## Album list

### list of albums on the site

- As a logged in or logged out user, I want to be able to view albums based on different categories.
  - When I'm on the /albums page:
    - I can view the trending, recommended, and/or search by filtered albums.
      - So that I can see the albums I can review and add to my albumLibrary.

## Likes

### View Likes

- As a logged in or logged out user, I want to be able to view likes on the various albums. 
  - When I'm on the /albums/:id & /albums pages:
    - I can view the various likes associated with the album
      - So that I can see how other people liked an album

### Destroy Likes

- As a logged in user, I want to be able to delete/destroy likes for the albums I have liked previously (I should not be able to delete likes for albums I have not liked)
  - When I'm on the /albums/:id page & /albums pages:
    - I can click the like button and it will remove my previous like
      - This way if I grow to no longer enjoy a album, I can remove that

### Create Likes

- As a logged in user, I want to be able to post likes for the albums that I enjoy
  - When I'm on the /albums/:id & /albums pages:
    - I can click the like button and it will add a like to the album
      - This way I can show off that I like this particular album and the world should take notice 

## Library Default (listen status)

### View Albums in Default Library (Listened Status)
- As a logged in user, I want to track whether or not I have listened to an album or will listen
  - When I'm on the "/" page or any sidebar page
    - I can view the albums I have listened to or want to listen to 
      -  This way I can track my potential next albums I may want to add to a library, add a like, or review

### Post Albums to Default Library (Listened Status)
- As a logged in user, I want to post whether or not I have listened to an album or will listen
  - When I'm on the "/" page or any sidebar page
    - I can click a button on the albums I have listened to or want to listen to 
      -  This way I can update my potential next albums I may want to add to a library, add a like, or review

### Delete Albums Default Library (Listened Status)
- As a logged in user, I want to delete whether or not I have listened to an album or will listen
  - When I'm on the "/" page or any sidebar page
    - I can click a button on the albums I have listened to or no longer want to listen to 
      -  This way I can update my potential next albums I may want to remove an album no longer considered for a library, add a like, or review

## Libraries Custom (user fully controlled)

### View Custom Libraries 
- As a logged in user, I can find libraries that compliment a style of music I'm seeking
  - When I'm on the "/users/:id" page
    - I can view the albums that I have added to my library or others have added to their libraries
      -  This way I can learn about albums that others recommend

### Create Custom Libraries 
- As a logged in user, I can create libraries that compliment a style of music I'm seeking
  - When I'm on the "/users/:id" & /albums pages
    - I can create a library with albums and post this for the public to see
      -  This way I can show off my brand of music 

### Update Custom Libraries 
- As a logged in user, I can update my own created libraries to keep the lists with the times
  - When I'm on the "/users/:id" & /albums pages
    - I can update a library with albums and post this for the public to see
      -  This way I can show off my brand of music 

### DELETE Custom Libraries 
- As a logged in user, I can delete my own created libraries I no longer wish the public to see
  - When I'm on the "/users/:id" page:
    - I can delete a library 
      -  This way I can remove a library I no longer feel is valuable
