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

If the above request is successful, the expected HTTP response is `{Status Code: "200", Message: "Calendar updated successfully!"}` and if failure occurs, the response `{
Status: 400,
Error : "ERROR_PROCESSING_REQUEST",
error_message: "We are sorry, at the moment we can’t process your request. 
Please try again later
”
}`
 is expected. 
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

If the POST request is successful, HTTP response `{Status: "201", Message: "Post created successfully"}` is expected. Whereas, upon the failure of the request, HTTP request `{Status: "400", Error: “ERROR_PROCESSING_REQUEST”,
error_message:” We are sorry, at the moment we can’t process your request. 
Please try again later”` is expected.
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

Upon the success of the request, `{ Status: 200, Message: "Dashboard successfully updated!"` is the HTTP response that is expected and, on the failure of the request, `{Status: "400", Error: “ERROR_PROCESSING_REQUEST”,
error_message:” We are sorry, at the moment we can’t process your request. 
Please try again later”` is the expected HTTP response.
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
### API URL: `/v1/notification`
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

On the success of the request, the expected HTTP response is `{ Status: 201 Message: "Successfully enabled the notifications!`. While on failure, `{Status: "400", Error: “ERROR_PROCESSING_REQUEST”,
error_message:” We are sorry, at the moment we can’t process your request. 
Please try again later”` is the expected response.