### **Users**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `name`             | string        | not null                  |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email , unique: true`

### **Address**

| column_name        | data type     | details                   |
| :-------------:    |:-------------:| :-----:                   |
| `id`               | integer       | not null, primary key     |
| `entity_id`        | integer       | not null, foreign key     |
| `entity_type`      | string        | not null                  |
| `line_1`           | string        | not null                  |
| `line_2`           | string        |                           |
| `city`             | string        | not null, primary key     |
| `state`            | string        | not null                  |
| `zipcode`          | integer       | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on [`entity_id , entity_type`] 

### **Restaurants**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `name`             | string        | not null                  |
| `contact_number`   | integer       | not null                  |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email , unique: true`

### **Items**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `name`             | string        | not null, indexed, unique |
| `description`      | string        |                           |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `name , unique: true`


### **ItemPrices**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `item_id`          | integer       | not null, foreign key     |
| `restaurant_id`    | integer       | not null, foreign key     |
| `order_id`         | integer       | not null, foreign key     |
| `price`            | integer       | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on [`item_id` ,`restaurant_id`]

### **Orders**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `restaurant_id`    | integer       | not null, foreign key     |
| `user_id`          | integer       | not null, foreign key     |
| `order_status`     | integer       | not null,default:0        |
| `delivery_status`  | integer       | not null,default:0        |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |


### **Reviews**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `order_id`         | integer       | not null, foreign key     |
| `restaurant_id`    | integer       | not null, foreign key     |
| `user_id`          | integer       | not null, foreign key     |
| `description`      | string        |                           |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |




