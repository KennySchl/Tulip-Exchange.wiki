# Postgres Database Schema
## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, PK              	|
| `email`           	| string    	| not null, indexed, unique 	|
| `first_name`         	| string    	| not null,             	|
| `last_name`          	| string    	| not null,             	|
| `password_digest` 	| string    	| not null                  	|
| `ssn_digest`      	| string    	| not null                  	|
| `phone_number`    	| integer   	| not null                  	|
| `date_of_birth`   	| date   	| not null                  	|
| `citizenship`     	| string    	| not null                  	|
| `balance`         	| decimal   	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique  	|
| `created_at`     	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `email, unique: true`
* index on `session_token, unique: true`
## `stocks`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, PK              	|
| `symbol`           	| string    	| not null, indexed, unique	|
| `name`           	| string    	| not null, indexed, unique 	|
| `created_at`     	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `symbol, unique: true`
* index on `name, unique: true`
## `watchlist_items`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, PK              	|
| `symbol_id`          	| string    	| not null, indexed, unique, FK	|
| `watchlist_id`        | integer    	| not null, indexed, unique, FK |
| `created_at`     	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `symbol_id, unique: true`
* index on `watchlist_id, unique: true`
* `symbol_id` references `assets`
* `watchlist_id` references `watchlists`
## `watchlists`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`           	| integer   	| not null, PK           	|
| `name`           	| string    	| not null, indexed, unique 	|
| `user_id`           	| integer    	| not null, FK           	|
| `created_at`     	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `name, unique: true`
* `user_id` references `users`