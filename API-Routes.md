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


# `API Routes`

## User Routes
   -  `/signup`
       - **POST** signs up a new user
   -  `/login`
       - **POST** logs a user in
   -  `/logout`
       - **GET** logs a user out
## Profile Route

   - `users/`
        - **GET** a list of users
        - **POST** create a user

  - `users/:id`
    - **GET** user by id
    - **PATCH** user by id
    - **DELETE** user by id



## Network
   - `/network`
      - **GET** gets all users


## API/USERS
   - `/user`
    - **GET** gets a list of users

  - `/user/:id`
    - **GET** get a single user
    - **PATCH** edit
    - **DELETE** delete