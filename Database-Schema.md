# Users
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |Integer    |not null, PK    |
|userName   |String(50) |not null, unique|
|firstName  |String(50) |not null, unique|
|bravoName  |String(50) |not null, unique|
|email      |String(255)|not null, unique|
|profileImg |String(1000)      |not null        |
|password   |Binary     |not null        |
|createdAt  |Date       |not null        |
|updatedAt  |Date       |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Routes` association
* Sequelize `belongsToMany` `Parks` through `Visited` association

# Bars
|column name|data type  |details         |
|-----------|-----------|----------------|
|id          |Integer      |not null, PK    |
|name        |String(25)   |not null, unique|
|description |String(1000) |not null        |
|phoneNumber |String       |not null        |
|longitude   |Numeric      |not null        |
|latitiude   |Numeric      |not null        |
|street      |String(255)  |not null        |
|state       |String(50)   |not null        |
|zipcode     |Integer      |not null        |
|barSeats    |Integer      |not null        |
|dayAndTime  |JSONB        |not null        |
|bannerImg   |String(1000) |not null        |
|ownerId     |Integer      |not null        |
|createdAt   |Date         |not null        |
|updatedAt   |Date         |not null        |
* unique index on `name`
* Sequelize `belongsToMany` `Parks` through `Locations` association

# Favorites
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |Integer    |not null, PK      |
|barId      |Integer    |not null          |
|userId     |Integer    |not null,FK(Users)|
|createdAt  |Date       |not null          |
|updatedAt  |Date       |not null          |
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsToMany` `Parks` through `RoutesParks` association

# Reviews/Reviews
|column name|data type  |details               |
|-----------|-----------|----------------------|
|id         |Integer    |not null, PK          |
|overall    |Integer    |not null              |
|food       |Integer    |not null              |
|service    |Integer    |not null              |
|ambience   |Integer    |not null              |
|value      |Integer    |not null              |
|review     |String(2500) |not null            |
|barId      |Integer    |not null              |
|userId     |Integer    |not null              |
|createdAt  |Date       |not null              |
|updatedAt  |Date       |not null              |
* unique index on `name`
* Sequelize `belongsToMany` `Users` through `Visited` association
* Sequelize `belongsToMany` `Routes` through `RoutesParks` association
* Sequelize `belongsToMany` `States` through `Locations` association


# Reservations
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |Integer    |not null, PK      |
|partySize  |Integer    |not null          |
|date       |Date       |not null          |
|time       |Date       |not null          |
|barId      |Integer    |not null, FK      |
|userId     |Integer    |not null, FK      |
|createdAt  |Date       |not null          |
|updatedAt  |Date       |not null          |
* Sequelize `hasMany` `Reviews` association

# Images
|column name|data type  |details             |
|-----------|-----------|--------------------|
|id         |Integer    |not null, PK        |
|photoUrl   |String     |not null, FK        |
|barId      |Integer    |not null            |
|createdAt  |Date       |not null            |
|updatedAt  |Date       |not null            |
* Sequelize `belongsTo` `Visited` association