# Database
## `Users`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| userName  | string(50)    | not null, unique  |
| email    | string(100)     | not null, unique   |
| hashedPassword | string.binary | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `Business`
| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| ownerId | integer    | not null，foreign key  |
| title | string(100)     | not null |
| imgUrl | string(256)| not null |
| description | textarea | not null |
| address | string(100) | not null |
| city | string(50)| not null |
| state | string(50) | not null |
| zipCode | string(20)| not null|
| lat | decimal | |
| lng | decimal | |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `ownerId` reference `Users` id

## `Reviews`
| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| userId | integer    | not null, foreign key  |
| businessId | integer | not null, foreign key  |
| rating | integer | not null |
| answer | textarea | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `userId` references `Users` id
* `businessId` references `Business` id
## `Reviews`
| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
|imgUrl| string| not null|
|businessId | integer| not null, foreign Key|
* `businessId` references `Business` id

# Schema Image
![schema](https://i.imgur.com/1vFDaaE.png)
