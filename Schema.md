# Database Schema

## `Users`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `username` | string | not null, unique, indexed |
| `email`| string| allow null, unique, indexed 	|
| `password_digest` | string | not null |
| `session_token` | string | not null  	|

+ index on `[username, email], unique: true 
+ email is optional, they can subscribe for notifications
+ `has_one` debt, the total amount owed. 
+ `has_many` friends, checks (IOU's), groups, comments.


## `Check's` 

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` 	|
| `name` | string | not null, indexed 	|
| `restaurant_id`| integer | `foreign_key`, not null	|
| `settled`| boolean | `default: false`	|
| `group_id`| integer | `foreign_key`, allow null	|
| `lender_id` | integer | `foreign_key`, allow null	|

+ `group_id` references `group`  
+ can be null, if only splitting with one other person.
+ `lender_id` references `user`, a user who paid the bill. (leader of the group)
+ belongs to a restaurant
+ keeps track of where check came from (restaurant)

**Restaurant's** 

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| id 	| integer 	| not null, primary_key 	|
| name 	| string 	| not null, indexed 	|
| location	| string	| not null 	|
| split_id ?| integer 	| foreign_key, not null	|

+ belongs to a group/check.
+ be able to map location, to keep track where each split occurred. 

**FRIENDS** 

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| id 	| integer 	| not null, primary_key 	|
| friend_id 	| integer 	| not null, 	|
| user_id	| integer 	| not null 	|
| IOU	| integer 	| allow null	|
| UOME  | integer 	| allow null	|

+ friends belong to a user 
+ user belongs to a friend

** COMMENTS**

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| id 	| integer 	| not null, primary_key |
| title 	| string 	| not null, indexed|
| comment	| string 	| not null |
| commenter_id	| integer | foreign_key, allow null|

+ belongs to commentator
+ title can be check name 

**GROUP**

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| id | integer | not null, primary_key |
| group_name 	| string | not null, indexed|
| leader_id	| integer | foreign_key, not null |
| participant_id| integer | foreign_key, allow null|

+ belongs to the one who opened a check.  
+ belongs a bunch of participants in the group.

**SPLIT** (Join table) 

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| id 	| integer | not null, primary_key |
| restaurant_id | integer | foreign_key, not null |
| check_id 	| integer | foreign_key, not null |
| user_id	| integer | foreign_key, not null|
| `split`	| boolean | `default: false`|
| group_id| integer | foreign_key, allow null	|
| friend_id| integer | foreign_key, allow null	|

+ a joins table, to store information about a check/split all in one place. 
+ easy access, to delete or remove properties from a user. 

