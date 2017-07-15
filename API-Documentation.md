# Tutor Me API Documentation

***


### GET: /api/initialize
Returns:

    {
        registered: boolean,
        user: {
            _id: String,
            __v: Number,
            local: {
                role: String, //Should be 'STUDENT' or 'TUTOR'
                school: String,
                preferences: Array, //only for role='TUTOR'
            }
            google: {
                email: String,
                name: String,
                token: String,
                refreshToken: String,
                image: String,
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


    
