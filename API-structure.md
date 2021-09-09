# Following are the API structure exposed for client use
## Calendar
### Type: GET
### API URL: `/v1/calendar/Fam_id?family_id=FAMILYid`
### RESPONSE
`{
Family_id: Integer
{
Fam_size,
{
User: [
{
Usr_id1,
Usr1_name,
Usr1_Calendar_id,
Usr1_Calendar_event_id,
Usr1_Calendar_event_name
},
{
Usr_id2,
Usr2_name,
Usr2_Calendar_id,
Usr_Calendar_event_id,
Usr_Calendar_event_name
}
]
}
}
}
`

***

### Type: POST
### API URL: `/v1/calendar`
### REQUEST
`{
Family_id: Integer
{
Usr_id,
Usr_name,
Usr_Calendar_id,
Usr_Calendar_event_id,
Usr_Calendar_event_name,
Usr_Calendar_event_date,
Usr_Calendar_event_time
}
}
`

If the above request is successful, the expected HTTP response is `200` and if failure occurs, the HTTP response `400` [bad response] is expected. 
***

***
##  Forum Dashboard
### Type: GET
### API URL: `/v1/forum/Fam_id=? family_id=FAMILYid`
### RESPONSE
`{
Family_id: Integer
{
User: [
{
Usr_id1,
Usr1_name,
Usr1_post_id,
Usr1_post_time,
Usr1_post_date
},
{
Usr_id2,
Usr2_name,
Usr2_post_id,
Usr2_post_time,
Usr2_post_date
}
]
}
}
`
***
### Type: POST
### API URL: `/v1/forum`
### REQUEST
`{
Family_id: Integer
{
Usr_id,
Usr_name,
Usr_post_id,
Usr_post_time,
Usr_post_date
}
}
`

If the POST request is successful, HTTP response `201` [created] is expected. Whereas, upon the failure of the request, HTTP request `400` is expected.
***

***
## Family Dashboard
### Type: GET
### API URL: `/v1/dashboard/Fam_id?family_id=FAMILYid`
### RESPONSE
`{
Family_id: Integer
{
Fam_Size,
{
Usr_id,
Usr_name,
Usr_Calendar_id,
},
Note_id,
Poll_id,
}
}
`
***
### Type: POST
### API URL: `/v1/dashboard`
### REQUEST
`{
Family_id: Integer
{
Fam_Size,
{
Usr_id,
Usr_name,
Usr_Calendar_id,
},
Note_id,
Poll_id,
}
}
`

Upon the success of the request, `200` is the HTTP response that is expected and, on the failure of the request, `400` is the expected HTTP response.
***

***
## Notification
### Type: GET
### API URL: `/v1/notification/Usr_id?user_id=USERid`
### RESPONSE
`{
Usr_id,
Usr_name,
Notif_id
}
`

***
### Type: POST
### API URL: `/v1/dashboard`
### REQUEST
`{
Usr_id,
Usr_name,
Event_id,
Event_name,
Event_date,
Event_time
Notif_id
}
`

On the success of the request, the expected HTTP response is `201`. While on failure, `400` is the expected response.