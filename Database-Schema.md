![](https://live.staticflickr.com/65535/51863534370_dd49a9ba51_b.jpg)

## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| email        | string    | not null, unique      |
| username        | string    | not null, unique      |
| hashedPassword | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

