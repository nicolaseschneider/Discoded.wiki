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

## **`Channels`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|server_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **`Memberships`**
***
|column-name|data-type|details
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null|
|server_id|integer|not null|

