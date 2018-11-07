# Database Schema

### `users`

|column name         | data type | details                    |
|--------------------|:---------:|---------------------------:|
|id	             | integer	 |  not null, primary key     |
|name    	     | string	 |  not null, indexed         |
|email	             | string	 |  not null, indexed, unique |
|password_digest     | string	 |  not null                  |
|profile_picture_url | string	 |                            |
|bio                 | text	 |                            |
|session_token	     | string	 |  not null, indexed, unique |
|created_at	     | datetime	 |  not null                  |
|updated_at	     | datetime	 |  not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`

### `groups`

|column name       | data type	   | details                   |
|------------------|:-------------:|:--------------------------|
|id	           | integer	   | not null, primary key     |
|user_id  	   | integer	   | not null, indexed, foreign key |
|title    	   | string	   | not null                  |
|group_picture_url | string	   | not null                  |
|city              | string	   | not null                  |
|description       | text	   | not null                  |
|longitude         | float	   | not null                  |
|latitude          | float	   | not null                  |
|private	   | boolean	   | not null                  |
|created_at	   | datetime	   | not null                  |
|updated_at	   | datetime	   | not null                  |

* `user_id` references users
* index on `user_id`

### `events`

|column name       | data type	   | details                   |
|------------------|:-------------:|:--------------------------|
|id	           | integer	   | not null, primary key     |
|user_id           | integer	   | not null, indexed, foreign key |
|group_id    	   | integer	   | not null, indexed, foreign key |
|title    	   | string	   | not null, indexed         |
|event_picture_url | string	   | not null                  |
|city              | string	   | not null                  |
|details           | text	   | not null                  |
|longitude         | float	   | not null                  |
|latitude          | float	   | not null                  |
|start_time	   | date	   | not null                  |
|end_time	   | date	   | not null                  |
|price	           | float	   | not null                  |
|group_id          | integer	   | not null                  |
|user_id           | integer	   | not null                  |
|created_at	   | datetime	   | not null                  |
|updated_at	   | datetime	   | not null                  |

* `user_id` references users
* `group_id` references groups
* index on `user_id`
* index on `group_id`

### `discussions`

|column name     | data type	| details                   |
|----------------|:------------:|:--------------------------|
|id	         | integer	| not null, primary key     |
|question    	 | string	| not null                  |
|user_id	 | integer	| not null, indexed, foreign key |
|group_id        | integer	| not null, indexed, foreign key |
|created_at	 | datetime	| not null                  |
|updated_at	 | datetime	| not null                  |

* `user_id` references users
* `group_id` references groups
* index on `user_id`
* index on `group_id`

### `comments`

|column name      | data type	| details                   |
|-----------------|:-----------:|:--------------------------|
|id	          | integer	| not null, primary key     |
|body    	  | string	| not null                  |
|user_id	  | integer	| not null, indexed, foreign key |
|commentable_type | string	| not null, indexed         |
|commentable_id   | integer	| not null, indexed         |
|created_at	  | datetime	| not null                  |
|updated_at	  | datetime	| not null                  |

* `user_id` references users
* `commentable_id` references commentable tables (Events & Discussions)
* index on `user_id`
* index on `commentable_id`
* index on `commentable_type`


### `interests`

|column name     | data type	 | details
|----------------|:-------------:|:--------------------------|
|id	         | integer	 | not null, primary key     |
|topic_titles  	 | string	 | not null                  |
|picture_url     | string	 | not null                  |
|created_at	 | datetime	 | not null                  |
|updated_at	 | datetime	 | not null                  |

### `user_interests`

|column name     | data type	 | details
|----------------|:-------------:|:-------------------------------|
|id	         | integer	 | not null, primary key          |
|user_id  	 | integer	 | not null, indexed, foreign key |
|interest_id     | integer	 | not null, indexed, foreign key |
|created_at	 | datetime	 | not null                       |
|updated_at	 | datetime	 | not null                       |

* `user_id` references users
* `interest_id` references interests
* index on `[:user_id, interest_id], unique: true`
* index on `:user_id, unique: true`

### `group_memberships`

|column name     | data type	 | details
|----------------|:-------------:|:-------------------------------|
|id	         | integer	 | not null, primary key          |
|user_id  	 | integer	 | not null, indexed, foreign key |
|group_id        | integer	 | not null, indexed, foreign key |
|created_at	 | datetime	 | not null                       |
|updated_at	 | datetime	 | not null                       |

* `user_id` references users
* `group_id` references interests
* index on `[:user_id, group_id], unique: true`
* index on `:user_id, unique: true`

### `event_responses`

|column name     | data type	 | details
|----------------|:-------------:|:-------------------------------|
|id	         | integer	 | not null, primary key          |
|user_id  	 | integer	 | not null, indexed, foreign key |
|event_id        | integer	 | not null, indexed, foreign key |
|created_at	 | datetime	 | not null                       |
|updated_at	 | datetime	 | not null                       |

* `user_id` references users
* `event_id` references events
* index on `[:user_id, event_id], unique: true`
* index on `:user_id, unique: true`

### `group_interests`

|column name     | data type	 | details
|----------------|:-------------:|:-------------------------------|
|id	         | integer	 | not null, primary key          |
|interest_id  	 | integer	 | not null, indexed, foreign key |
|group_id        | integer	 | not null, indexed, foreign key |
|created_at	 | datetime	 | not null                       |
|updated_at	 | datetime	 | not null                       |

* `group_id` references users
* `interest_id` references events
* index on `[:group_id, interest_id], unique: true`
* index on `:group_id, unique: true`

* index on username, unique: true
* index on session_token, unique: true

### `event_interests`

|column name     | data type	 | details
|----------------|:-------------:|:-------------------------------|
|id	         | integer	 | not null, primary key          |
|interest_id  	 | integer	 | not null, indexed, foreign key |
|event_id        | integer	 | not null, indexed, foreign key |
|created_at	 | datetime	 | not null                       |
|updated_at	 | datetime	 | not null                       |

* `user_id` references users
* `interest_id` references events
* index on `[:event_id, interest_id], unique: true`
* index on `:event_id, unique: true`
