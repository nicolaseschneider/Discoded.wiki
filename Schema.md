# Database Schema
***
## **`Users`**

|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|session_token|string|not null, indexed, unique|
|profile_image|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `username, unique: true`
* index on `session_token, unique: true`

## **`Servers`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|image|string| / |
|moderator_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `moderator_id` references `users`
## **`Channels`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|server_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `server_id` references `servers`


## **`Memberships`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null|
|location_id|integer|not null|
* `user_id` references `users`
* `location_id` references `servers` and `channels`
* `[user_id, location_id] unique: true`

## **`Posts`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|author_id|integer|not null|
|channel_id|integer|not null|
|body|string|not null|
|image|string| \ |
* `author_id` references `users`
* `channel_id` references `channels`




