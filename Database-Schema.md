### `users`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `pic_url` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
---
### `recipes`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `author` | string | not null |
| `img_url` | string | not null |
| `rating` | integer | |
| `difficulty` | string | not null |
| `preparation_min` | integer | |
| `baking_min` | integer | |
| `resting_min` | integer | |
| `ingredient_ids` | integer | not null |
| `text` | text | not null | 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

  
**Note**: rich text editor for `text`?   

---
### `stories`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `author` | string | not null |
| `img_url` | string | not null |
| `like_num` | integer | |
| `text` | text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | 

       
**Note**: rich text editor for `text`?   

---
### `videos`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `video_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | 

**Note**: `video_url` is Vimeo/Youtube   

---
### `recipe_comments`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `recipe_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `comment_id` | integer | |
| `like_num` | integer | |
| `text` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | 


**Note**: `comment_id` is in table   

---
### `story_comments`
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `story_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `comment_id` | integer | |
| `like_num` | integer | |
| `text` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | 

**Note**: `comment_id` is in table
