# Backend routes

## `Root` 
- `GET /` `StaticPagesController#root`

## `Users`

- `GET /api/users`  fetch user
- `POST /api/users`  create new user 

## `Session`
- `POST /api/session` Sign in 
- `DELETE /api/session` Sign out 

## `Tabs`

- `GET /api/tabs` - returns relevant Bills
- `GET /api/tabs/:id` - returns Bill
- `POST /api/tabs` - creates a Bill

## `Restaurants`

- `GET /api/restaurants` - displays all restaurants user has opened tabs in
- `GET /api/restaurants/:id` - can look at all the tabs associated to one restaurant
- `post /api/tab_id/restaurants/new` - add a restaurant to a tab  

## `Friends`

- `GET /api/friends` - displays all friends
- `GET /api/friends/:id` - displays all the tabs opened with friend, also if in group together

## `Commenters`

- `GET /api/comments` - displays all restaurants user has opened tabs in
- `GET /api/user_id/tab_id/comment/new` - make a new comment

## `Groups`

- `GET /api/groups` - displays all groups user is currently in
- `GET /api/groups/:id` - display all the friends in the group and all the tabs
