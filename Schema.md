### **Users**

| column_name        | data type     | details                   |
| -------------      |:-------------:| -----:                    |
| `id`               | integer       | not null, primary key     |
| `fname`            | string        | not null                  |
| `lname`            | string        | not null                  |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |

* index on `email , unique: true`
