![test](https://live.staticflickr.com/65535/51876307589_353b970a07.jpg)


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
| name     | varchar    | not null      |
| listingType     | varchar    | not null      |
| guests        | integer    | not null      |
| beds        | integer    | not null      |
| bedrooms        | integer    | not null      |
| bathrooms        | integer    | not null      |
| description        | varchar    | not null, unique      |
| address        | varchar    | not null, unique      |
| city        | varchar    | not null      |
| state        | varchar    | not null      |
| country        | varchar    | not null      |
| lat | decimal    | not null              |
| lng | decimal    | not null              |
| price | decimal    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
* `userId` references `Users` table


## Images
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| listingId        | integer    | not null      |
| url        | varchar    | not null      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
* `listingId` references `Listings` table


## Bookings
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | integer    | not null      |
| listingId        | integer    | not null      |
| startDate        | datetime | not null      |
| endDate        | datetime | not null      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
* `userId` references `Users` table
* `listingId` references `Listings` table

## Reviews
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | integer    | not null      |
| listingId        | integer    | not null      |
| review        | text    | not null      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
* `userId` references `Users` table
* `listingId` references `Listings` table