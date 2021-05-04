# `API Routes`
## Session Routes
   -  `signup`
       - **POST** signs up a new user
   -  `login`
       - **POST** logs a user in
   -  `logout`
       - **GET** logs a user out

## Profile Route
   - `users/`
        - **GET** a list of users
        - **POST** create a user

  - `users/:id`
    - **GET** user's profile by id
    - **PATCH** user's profile  by id
    - **DELETE** user's profile by id

## Network
   - `explore`
      - **GET** gets all users
      <!-- (is this the same as users GET?) -->

## Search
  - `search`

## Posts
  - `posts`
      - **GET** all posts
      - **POST** creates either a text post or a photo (AWS) post with caption
  - `/posts/:id`
      - **PATCH** a post
      - **DELETE** a post

## Comments
  - `posts/:id/comments`
    - **POST** creates a comment on a post

   - `posts/:id/comments/:comment_id`
      - **PATCH** a single comment
      - **DELETE** a single comment

## Post Likes
  - `/:id/like`
      - **POST** adds a like to a post
  - `/like/:id`
      - **DELETE** deletes a like to a post
## Skills
  - `skills`
      - **POST** creates a skill
  - `skills/:id`
      - **PATCH** a skill
      - **DELETE** a skill

HOME PAGE
* Nav bar component
  -  Search bar
  -  Displays a row Home, Network, Gigs and Me (dropdown)

FEED PAGE
* Nav bar component
  -  Search bar

* shows all the posts a user follows before posts from non-followers


PROFILE PAGE
* Nav bar component
  -  Search bar

* Cover photo
* Profile Photo
* Headline
* About
* Skills
* Contact (email, website, social media links)
* Favorite Experience
* Latest Activity (gets a list of all their posts)
