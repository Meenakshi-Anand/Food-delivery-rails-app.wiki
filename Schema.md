### **Users**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `name`             | string        | not null                  |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `contact_no`       | integer       | not null                  |
| `entity_id`        | integer       | not null , foreign key    |
| `entity_type`      | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email`,`unique: true`

### **Consumers**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **Restaurants**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `delivery_range`   | integer       | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **WorkingHours**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `date`             | date          | not null, unique,indexed  |
| `start_time`       | time          | not null                  |
| `end_time`         | time          | not null                  |
| `restaurant_id`    | integer       | not null,foreign key      |
| `status`           | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `date`,`unique: true`

### **Address**

| column_name        | data type     | details                   |
| :-------------:    |:-------------:| :-----:                   |
| `id`               | integer       | not null, primary key     |
| `line_1`           | string        | not null                  |
| `line_2`           | string        |                           |
| `city`             | string        | not null                  |
| `state`            | string        | not null                  |
| `country`          | string        | not null                  |
| `zipcode`          | integer       | not null                  |
| `user_id`          | integer       | not null, foreign key     |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **FoodItems**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `name`             | string        | not null, indexed, unique |
| `price`            | integer       | not null                  |
| `description`      | string        |                           |
| `restaurant_id`    | integer       | not null, foreign key     |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `name , unique: true`

### **Orders**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `cart_id`          | integer       | not null, foreign key     |
| `status`           | integer       | not null,default:0        |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **Carts**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `consumer_id`      | integer       | not null, foreign key     |
| `restaurant_id`    | integer       | not null, foreign key     |
| `order_status`     | integer       | not null,default:0        |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **CartItems**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `cart_id`          | integer       | not null, foreign key     |
| `food_item_id`     | integer       | not null, foreign key     |
| `quantity`         | integer       | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

### **Reviews**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `order_id`         | integer       | not null, foreign key     |
| `description`      | text          | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |




