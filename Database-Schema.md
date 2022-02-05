![](https://live.staticflickr.com/65535/51863534370_dd49a9ba51_b.jpg)

## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| username        | string    | not null, unique      |
| email        | string    | not null, unique      |
| hashedPassword | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Listings
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | int    | not null      |
| name        | varchar    | not null      |
| address        | varchar    | not null unique      |
| city        | varchar    | not null      |
| state        | varchar    | not null      |
| country        | varchar    | not null      |
| lat | decimal    | not null              |
| lng | decimal    | not null              |
| price | decimal    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Images
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| listingId        | integer    | not null      |
| url        | varchar    | not null      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
