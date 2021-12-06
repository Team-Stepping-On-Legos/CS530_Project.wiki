List of API endpoints (usage can be found in the code itself, and Google calendar API documentation is also found in the code comments)
1. /notify

    GET /previousByEvent/[id]
        Returns a list of notifications associated with the event(s) provided in the query string

    GET /previousByCategory/[categories]
        Returns a list of notifications associated with the category(ies) provided in the query string

    POST /send
        Sends a new notification with information in the POST body

2. api/categories

    GET /
        Returns a list of all categories available from the database

3. api/events
    
    GET /
        Returns all Google calendar events directly from their API. 

    GET /?categories=[Category1,Category2...]
        Returns Google calendar events matching the categories assigned to them in our system

    POST /
        Creates a new Google calendar event

    GET /[id]
        Returns detail about a single Google calendar event by ID

    DELETE /[id]
        Deletes the Google calendar event with the given ID

    PUT /[id]
        Updates the Google calendar event with the given ID
