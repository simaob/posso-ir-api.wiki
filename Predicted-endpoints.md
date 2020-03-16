**Endpoint** - GET `/stores?location=x,y` 

**Description** - Retrieves a list of stores within a radius R (to be defined) from the sent location.

**Response Data** - Format: JSONAPI. Attributes: name, location (address + coordinates), timestamp, status(1-10)


***

**Endpoint** - GET `/stores/:id`

**Description** - Retrieves a single store

**Response Data** - Format: JSONAPI. Attributes: Same as before, but with only one element 

***

**Endpoint** - POST `/stores/:id/going`

**Description** - Notifies the server that the user is planning on going to a specific store

**Request Data** - JSONAPI format. Timestamp, expected time to go, expected visit duration

**Authorization Header** - JWT

**Response Data** - Format: JSONAPI. Attributes: Store.

***

**Endpoint** - POST `/stores/:id/check-in`

**Description** - Notifies the server of the current status of the store

**Request Data** - JSONAPI format. Timestamp, value (1-10)

**Authorization Header** - JWT

**Response Data** - Format: JSONAPI. Attributes: Store.

