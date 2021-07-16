# Database
## `users`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(50)    | not null    |
| email    | string(100)     | not null, unique   |
| hashedPassword | string.binary | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |