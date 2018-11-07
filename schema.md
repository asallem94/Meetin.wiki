# Database Schema

`users`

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

* index on username, unique: true
* index on session_token, unique: true

`groups`
|column name       | data type	   | details                   |
|------------------|:-------------:|:--------------------------|
|id	           | integer	   | not null, primary key     |
|title    	   | string	   | not null, indexed         |
|group_picture_url | string	   | not null                  |
|city              | string	   | not null                  |
|description       | text	   | not null                  |
|longitude         | string	   | not null                  |
|latitude          | string	   | not null                  |
|private	   | boolean	   | not null                  |
|created_at	   | datetime	   | not null                  |
|updated_at	   | datetime	   | not null                  |

`events`
|column name       | data type	   | details                   |
|------------------|:-------------:|:--------------------------|
|id	           | integer	   | not null, primary key     |
|title    	   | string	   | not null, indexed         |
|event_picture_url | string	   | not null                  |
|city              | string	   | not null                  |
|details           | text	   | not null                  |
|longitude         | float	   | not null                  |
|latitude          | float	   | not null                  |
|start_time	   | date	   | not null                  |
|end_time	   | date	   | not null                  |
|price	           | float	   | not null                  |
|created_at	   | datetime	   | not null                  |
|updated_at	   | datetime	   | not null                  |

`discussions`
|column name     | data type	| details                   |
|----------------|:------------:|:--------------------------|
|id	         | integer	| not null, primary key     |
|question    	 | string	| not null                  |
|author_id	 | string	| not null, indexed, unique |
|group_id        | string	| not null                  |
|created_at	 | datetime	| not null                  |
|updated_at	 | datetime	| not null                  |

`comments`
|column name     | data type	| details                   |
|----------------|:------------:|:--------------------------|
|id	         | integer	| not null, primary key     |
|question    	 | string	| not null                  |
|author_id	 | string	| not null, indexed, unique |
|group_id        | string	| not null                  |
|created_at	 | datetime	| not null                  |
|updated_at	 | datetime	| not null                  |
* index on username, unique: true
* index on session_token, unique: true

`replies`
|column name     | data type	 | details                   |
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`interests`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`user_interests`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`group_memberships`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`event_responses`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`group_interests`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`event_interests`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|name    	 | string	:|: not null, indexed         |
|email	         | string	:|: not null, indexed, unique |
|password_digest | string	:|: not null                  |
|profile picture | string	:|:                           |
|bio             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true
