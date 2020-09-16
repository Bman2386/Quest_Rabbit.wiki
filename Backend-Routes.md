# HTML 
* `Get / StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` Displays Adventurers available for a category
* `POST /api/session` Sign up
## `Session`
* `POST api/session` log in
* `DELETE api/session` log out
## `Quests`
* `GET api/quests` Display active quests
* `GET api/quests/id` Displays an active quest
* `POST api/quests` Create a quest
* `DELETE api/quests/id` Complete a quest
## Adventurer Details
* `GET api/adventurer details/id` Display information about an adventurer
* `PATCH api/adventurer details/id` Update an Adventurers pitch
## Reviews
* `GET api/reviews/id` View the reviews for an adventurer
* `POST api/reviews/id` Create a review of an adventurer
## Categories
* `GET api/categories` View all available categories
* `GET api/categories` Show details about a category