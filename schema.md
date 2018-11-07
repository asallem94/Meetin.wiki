# Database Schema

`users`
|column name         | data type | details                    |
|--------------------|:---------:|---------------------------:|
|id	             | integer	 |  not null, primary key     |
|name    	     | string	 |  not null, indexed         |
|email	             | string	 |  not null, indexed, unique |
|password_digest     | string	 |  not null                  |
|profile_picture_url | string	 |                            |
|bio                 | string	 |                            |
|session_token	     | string	 |  not null, indexed, unique |
|created_at	     | datetime	 |  not null                  |
|updated_at	     | datetime	 |  not null                  |
* index on username, unique: true
* index on session_token, unique: true

`groups`
|column name     | data type	details
|----------------|:-------------:|:---------------------------|
|id	         | integer	:|: not null, primary key     |
|title    	   | string	:|: not null, indexed         |
|group_picture_url	         | string	:|: not null, indexed, unique |
|city | string	:|: not null                  |
|description | string	:|:                           |
|location             | string	:|:                           |
|session_token	 | string	:|: not null, indexed, unique |
|created_at	 | datetime	:|: not null                  |
|updated_at	 | datetime	:|: not null                  |
* index on username, unique: true
* index on session_token, unique: true

`events`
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

`discussions`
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

`comments`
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

`replies`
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
