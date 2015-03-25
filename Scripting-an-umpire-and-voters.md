The glue application, as it is now, scripts HTTP requests between services. 

What about being able to script interactions that take place over an event queue or pub-sub channels?
* Script would enforce the rules that an Umpire service follows in order to "respond" to a request

### Example: Authentication via voters
* Umpire has rules that state that 3 voters must respond with 'success'
 * Account exists for email
 * Password matches
 * Account is not locked (too many failed logins)
* Umpire pops an event on the queue

    {"type":"authentication.attempt", "email":"john@the-head.net", "password": "already-hashed", "poll-id":"unique string for this poll"}

