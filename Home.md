# Tutor Me API Documentation

***


### GET: /api/initialize
Returns:

    {
        registered: boolean,
        user: {
            _id: String,
            __v: Number,
            google: {
                email: String,
                name: String,
                token: String,
                id: String
            }
        }
    }

### POST: /api/initialize
Requires:

    {
        body: {
            role: String,
            school: String,
            preferences: Array
        }
    }
Returns:

    {
        updated: boolean,
        user: object
    }

### GET: /api/rooms
Returns:

    {
        rooms: {
            _id: String,
            __v: Number,
            subject: String,
            grade: String,
            occupants: Number
        }
    }

### POST: /api/rooms
Requires:

    {
        body: {
            subject: String,
            grade: String
        }
    }

Returns:

    {
        created: boolean,
        room: object
    }


    
