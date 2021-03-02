Schema of the SQLAlchemy database

[[https://github.com/lettemax/zipnodes/blob/main/images/db_schema.PNG]]

## `Nodes`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| full_name    | string    | not null |
| email       | string    | not null, unique |
| hashed_password | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
| zip_code | integer | not null |
* unique constraint on `email`
* SQLAlchemy `hasMany` `Applications` association
* SQLAlchemy `hasMany` `Reviews` association


## `Nonprofits`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| name    | string    | not null, unique |
| email       | string    | not null, unique |
| hashed_password | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
| zip_code | integer | not null |
* unique constraint on `email`
* unique constraint on `name`
* SQLAlchemy `hasMany` `Orders` association
* SQLAlchemy `hasMany` `Reviews` association

## `Orders`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| nonprofit_id    | integer    | not null, foreign key references Nonprofits.id |
| title | string | not null |
| description | string | not null |
| location | string | not null |
| virtual | boolean | not null |
| start_time | datetime | not null |
| duration | integer | not null |
| karma | integer | not null |
| status | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* SQLAlchemy `hasMany` `Applications` association
* SQLAlchemy `hasMany` `Reviews` association

## Applications 
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| node_id    | integer    | not null, foreign key references Nodes.id |
| order_id | integer | not null, foreign key references Orders.id |
| status | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* SQLAlchemy `belongsTo` `Orders` association
* SQLAlchemy `belongsTo` `Nodes` association

## Reviews 
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| application_id    | integer    | not null, foreign key references Applications.id |
| node_id    | integer    | not null, foreign key references Nodes.id |
| nonprofit_id | integer | not null, foreign key references Nonprofits.id |
| status | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* SQLAlchemy `belongsTo` `Applications` association
* SQLAlchemy `belongsTo` `Nodes` association
* SQLAlchemy `belongsTo` `Nonprofits` association





