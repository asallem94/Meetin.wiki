# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## Groups
* POST /api/groups - create groups
* GET /api/groups/:groupId - show group
* PATCH /api/groups/:groupId - update group
* GET /api/groups - show all groups
## Events
* POST /api/events - create events
* GET /api/events/:groupId - show event
* PATCH /api/events/:groupId - update event
* GET /api/events - show all events
## Group Membership
* POST /api/group-membership - join group
* DELETE /api/group-membership/:membershipId - unjoin group
## Event Attendance
* POST /api/event-attendance - attend event
* DELETE /api/event-attendance/:attendanceId - don't attend