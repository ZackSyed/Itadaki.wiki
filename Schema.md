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
| `name` | string | not null     |
| `restaurant_id`| integer | `foreign_key`, not null	|
| `settled`| boolean | `default: false`	|
| `total` | integer | not null	|
| `group_id`| integer | `foreign_key`, allow null	|
| `lender_id` | integer | `foreign_key`, allow null	|

+ `group_id` references `group`  
+ can be null if only splitting with one other person.
+ `lender_id` references `user`, a user who paid the bill. (leader of the group)
+ `restaurant_id` references `restaurant`

## `Restaurant's`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `name` | string | not null, indexed 	|
| `location` | string | not null |

+ be able to map location, to keep track where each split occurred. 
+ index on `[name]`

## `FRIENDS`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` 	|
| `friend_id` | integer | not null, 	|
| `user_id`  | integer | not null 	|
| `accepted`| boolean |`default: false`	|

+ `friend_id` references `user` 
+ `user_id` references `user`, who carries the friend list

## `COMMENTS`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `check_id`	| string | not null |
| `comment`	| body 	| not null |
| `commenter_id`| integer | `foreign_key`, allow null|

+ `commenter_id` commentator references `user`
+ `check_id` references `check`

## `GROUP`

| column name |  data type  | details 	|
|-------------| --------------|---------------|
| `id` | integer | not null, `primary_key` |
| `group_name` | string | not null, indexed |
| `participant_id` | integer | `foreign_key`, allow null|

+ `participant_id` references `user` 
+  index on `[group_name]`

## `SPLIT` (Join table) 

|  column name 	| data type |  details 	|
|---------------|--------------|---------------|
| `id` | integer | not null, `primary_key` |
|`check_id`| integer| `foreign_key`, not null |
| `user_id`| integer | `foreign_key`, not null|
| `amount_owed`	| integer | allow null |
| `paid` | boolean | `default: false` |


+ a joins table, to store information about a check/split all in one place. 
+ easy access, to delete or remove properties from a user. 
+ `check_id` references `check`
+ `user_id` references `user`  


