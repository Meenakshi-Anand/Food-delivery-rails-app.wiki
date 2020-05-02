### **Users**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `fname`            | string        | not null                  |
| `lname`            | string        | not null                  |
| `email`            | string        | not null, indexed, unique |
| `birthday`         | datetime      | not null                  |
| `sex`              | string        | optional                  |
| `bio`              | text          | optional                  |
| `profile_image_url`| string        | optional                  |
| `cover_image_url`  | string        | optional                  |
| `password_digest`  | string        | not null                  |
| `session_token`    | string        | not null, indexed, unique                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email , unique: true`
* index on `session_token , unique: true`

### **Friends**

| column_name        | data type     | details                        |
| -------------      |:-------------:| -----:                         |
| `id`               | integer       | not null, primary key          |
| `requestor_id`     | integer       | not null, indexed, foreign key |
| `approver_id`      | integer       | not null, indexed, foreign key |
| `approval_status`  | boolean       | not null                       |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |

* index on `requestor_id`,`requestor_id` references users
  (user who initiating the friend request)
* index on `approver_id`,`approver_id` references users
  (user to whom the friend request is sent)
* `approval_status` - default value : false 

### **Posts**

|  column_name       | data type     | details                        |
| -------------      |:-------------:| -----:                         |
| `id`               | integer       | not null, primary key          |
| `author_id`        | integer       | not null, indexed, foreign key |
| `wall_id`          | integer       | not null, indexed, foreign key |
| `body`             | text          | not null                       |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |


* index on `author_id`,`author_id` references users
* index on `wall_id`,`wall_id` references users 
   (user on whose wall the author is posting)


### **Comments**

| column_name        | data type     |  details                       |
| -------------      |:-------------:| -----:                         |
| `id`               | integer       | not null, primary key          |
| `author_id`        | integer       | not null, indexed, foreign key |
| `post_id`          | integer       | not null, indexed, foreign key |
| `body`             | text          | not null                       |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |

* index on `author_id`,`author_id` references users
* index on `post_id`,`post_id` references posts 
  (post to which user is commenting)