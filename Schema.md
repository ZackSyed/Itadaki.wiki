# Database Schema

## `Users`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `username` | string | not null, unique, indexed |
| `email`| string| allow null, unique, indexed 	|
| `password_digest` | string | not null |
| `session_token` | string | not null  	|

+ index on `[username, email], unique: true`
+ email is optional, they can subscribe for notifications
+ `has_one` debt, the total amount owed. 
+ `has_many` friends, checks (IOU's), groups, comments.


## `Tabs` 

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

## `Restaurants`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `name` | string | not null, indexed 	|
| `longitude` | string | not null |
| `latitude` | string | not null |

+ be able to map location, to keep track where each split occurred. 
+ index on `[name]`

## `Friends`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` 	|
| `friend_id` | integer | not null, 	|
| `user_id`  | integer | not null 	|
| `accepted`| boolean |`default: false`	|

+ `friend_id` references `user` 
+ `user_id` references `user`, who carries the friend list

## `Comments`

|  column name 	|   data type 	|   details 	|
|---------------| --------------|---------------|
| `id` 	| integer | not null, `primary_key` |
| `tab_id`	| string | not null |
| `comment`	| body 	| not null |
| `commenter_id`| integer | `foreign_key`, allow null|

+ `commenter_id` commentator references `user`
+ `tab_id` references `tab`

## `Group`

| column name |  data type  | details 	|
|-------------| --------------|---------------|
| `id` | integer | not null, `primary_key` |
| `group_name` | string | not null, indexed |
| `participant_id` | integer | `foreign_key`, not null|

+ `participant_id` references `user` 
+  index on `[group_name]`

## `Split` (Join table) 

|  column name 	| data type |  details 	|
|---------------|--------------|---------------|
| `id` | integer | not null, `primary_key` |
|`tab_id`| integer| `foreign_key`, not null |
| `user_id`| integer | `foreign_key`, not null|
| `amount_owed`	| integer | allow null |
| `paid` | boolean | `default: false` |


+ a joins table, to store information about a check/split all in one place. 
+ easy access, to delete or remove properties from a user. 
+ `tab_id` references `tab`
+ `user_id` references `user`  


