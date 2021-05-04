![](https://raw.githubusercontent.com/mimike/hangIn/main/public/images/schema.png)

# `Users`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| email       | String    | not null,  unique |
| first_name    | String    | not null |
| last_name    | String    | not null |
| hashed_password | String | not null|
| city    | String    | not null |
| state   | String    | not null |
| headline      | String    | 
| avatar_url  | String   |          |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |



# `Posts`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| author_id      | Integer   | not null, foreign key |
| media_url    | String    | not null |
| text_body    | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `author_id` references `Users` table



# `PostLikes`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id      | Integer   | not null, foreign key |
| post_id      | Integer   | not null,  foreign key |
  * `user_id` references `Users` table
  * `post_id` references `Posts` table
 


# `Comments`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| author_id      | Integer   | not null, foreign key |
| post_id      | Integer   | not null , foreign key |
| comment_text     | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `post_id` references `Posts` table



# `Followers`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| followee_id | Integer   | not null , foreign key |
| user_id      | Integer   | not null, foreign key |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `followee_id` references `Users` table

# `Skills`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id | Integer   | not null , foreign key |
| skill_name      | String   | 
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
   * `user_id` references `Users` table

