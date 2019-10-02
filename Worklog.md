
## A. POST/worklog
It is request to enter the Date, Feature, EstimatedWorkTime of a user.

#### Body
```json
{
      	
        "UserID":"7",
	"ProjectID":"2",
	"EstimateWorkTime":6,
	"Feature":"Web-Api",
	"Date":"2019-07-03"
}
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Worklog Id |
| Message | null | Successfully Uploaded |

#### Sample Response
```json
{
   
    "status": true,
    "message": "Successfully uploaded.",
    "data": {
        "worklogID": 8,
        "projectID": 2,
        "userID": 7,
        "date": "2019-07-03T00:00:00",
        "estimateWorkTime": 6,
        "feature": "Web-Api",
        "projectTitle": null,
        "fullName": null,
        "address": null,
        "actualWorkTimeStart": "0001-01-01T00:00:00",
        "actualWorkTimeEnd": "0001-01-01T00:00:00",
        "totalWorkTime": 0,
        "dateAdded": "2019-07-03T05:18:12.133166Z",
        "dateModified": "2019-07-03T05:18:12.1332791Z",
        "timeLog": null,
        "timelogs": null
    }
}
```


## B. GET/GetById
It is request to get a worklog by ExistingId in Worklog

```
     getbyid?id=2
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid User Id |
| Message | ExistingUser |Successfully loaded |

#### Sample Response
```json
{
      "status": true,
    "message": "Successfully loaded.",
    "data": {
        "worklogID": 2,
        "projectID": 1,
        "userID": 3,
        "estimateWorkTime": 6,
        "feature": "Android",
        "actualWorkTimeStart": "2019-06-13T09:00:00",
        "actualWorkTimeEnd": "2019-06-13T22:00:00",
        "totalWorkTime": 13,
        "dateAdded": "2019-06-13T09:00:00",
        "dateModified": "2019-06-13T09:00:00"
    }
}
```



## C. GET/ProjectID
It is request to get a projectID by ExistingId in Worklog

```
     projectid?projectid=1
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Project Id |
| Message | worklogs|Successfully loaded |

#### Sample Response
```json
{
       "status": true,
    "message": "Successfully loaded.",
    "data": [
        {
            "worklogID": 1,
            "projectID": 1,
            "userID": 1,
            "estimateWorkTime": 6,
            "feature": "Android",
            "actualWorkTimeStart": "2019-06-13T08:00:00",
            "actualWorkTimeEnd": "2019-06-13T18:00:00",
            "totalWorkTime": 10,
            "dateAdded": "2019-06-13T08:00:00",
            "dateModified": "2019-06-13T08:00:00"
  },
        {
            "worklogID": 2,
            "projectID": 1,
            "userID": 3,
            "estimateWorkTime": 8,
            "feature": "Web-Api",
            "actualWorkTimeStart": "2019-06-13T09:00:00",
            "actualWorkTimeEnd": "2019-06-13T22:00:00",
            "totalWorkTime": 13,
            "dateAdded": "2019-06-13T09:00:00",
            "dateModified": "2019-06-13T09:00:00"
        }
]
}
```


## D. GET/Feature
It is request to get a feature by feature name in Worklog

```
    feature?Feature=Android
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid feature |
| Message | ExistingFeature |Successfully loaded |

#### Sample Response
```json
{
      "status": true,
    "message": "Successfully loaded.",
    "data": [
        {
            "worklogID": 1,
            "projectID": 1,
            "userID": 1,
            "estimateWorkTime": 6,
            "feature": "Android",
            "actualWorkTimeStart": "2019-06-13T08:00:00",
            "actualWorkTimeEnd": "2019-06-13T18:00:00",
            "totalWorkTime": 10,
            "dateAdded": "2019-06-13T08:00:00",
            "dateModified": "2019-06-13T08:00:00"
     }
]
}
```


## E. GET/UserID
It is request to get a user by user id from Worklog

```
       userid?userid=7
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid userid |
| Message | ExistingFeatute |Successfully loaded |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully loaded.",
    "data": [
        {
            "worklogID": 7,
            "projectID": 9,
            "userID": 7,
            "date": "2019-07-02T00:00:00",
            "estimateWorkTime": 8,
            "feature": "Android",
            "projectTitle": null,
            "fullName": null,
            "address": null,
            "actualWorkTimeStart": "0001-01-01T00:00:00",
            "actualWorkTimeEnd": "0001-01-01T00:00:00",
            "totalWorkTime": 0,
            "dateAdded": "2019-07-02T06:31:46.7916083",
            "dateModified": "2019-07-02T06:31:46.7917548",
            }
    ]
}
```

## F. PUT/UpdateWorklog
It is request to Update a worklog by ExistingId in Worklog.


#### Body
```json
{
     	"WorklogID":"2",
	"ProjectID":"1",
	"UserID":"3",
	"EstimateWorkTime":8,
	"Feature":"Web-Api",
	"ActualWorkTimeStart":"09:00:00",
	"ActualWorkTimeEnd":"22:00:00"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid WorklogId |
| Message | ExistingWorklog | Successfully Updated |


#### Sample Response
```json
{
   
    
   "status": true,
    "message": "Successfully updated.",
    "data": {
        "worklogID": 2,
        "projectID": 1,
        "userID": 3,
        "estimateWorkTime": 8,
        "feature": "Web-Api",
        "actualWorkTimeStart": "2019-06-13T09:00:00",
        "actualWorkTimeEnd": "2019-06-13T22:00:00",
        "totalWorkTime": 13,
        "dateAdded": "2019-06-13T09:00:00",
        "dateModified": "2019-06-13T09:00:00"
    }
}
```




## G. DELETE/DeleteWorklog
It is request to Delete a Worklog by ExistingId in Worklog.


#### Body
```json
{
     "WorklogID":"2"
     
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid WorklogId |
| Message | ExistingWorklog | Successfully Deleted |


#### Sample Response
```json
{
   
    
    "status": true,
    "message": "Successfully Deleted.",
    "data": {
        "worklogID": 2,
        "projectID": 1,
        "userID": 3,
        "estimateWorkTime": 8,
        "feature": "Web-Api",
        "actualWorkTimeStart": "2019-06-13T09:00:00",
        "actualWorkTimeEnd": "2019-06-13T22:00:00",
        "totalWorkTime": 13,
        "dateAdded": "2019-06-13T09:00:00",
        "dateModified": "2019-06-13T09:00:00"
    }
       
    }
}
```


## H. GET/GetAllWorklogs
It is request to get all worklogs by filtering, searching with any parameters that mention in getallworklogs that are join and group by  WorklogID in worklogs with the tables Project,User and Timelog by start, limit, ProjectID, UserID,
TimelogID, Feature, 

```
  getallworklogs?start=0&limit=3

```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid  Id |
| Message | ExistingUsers |Successfully loaded |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully loaded.",
    "data": [
        {
            "worklogID": 1,
            "projectID": 2,
            "userID": 1,
            "date": "0001-01-01T00:00:00",
            "estimateWorkTime": 0,
            "features": "Android",
            "projectTitle": "Feebak",
            "fullName": "Faseela A",
            "address": "Aran Villa",
            "actualWorkTimeStart": "0001-01-01T00:00:00",
            "actualWorkTimeEnd": "0001-01-01T00:00:00",
            "totalWorkTime": 0,
            "dateAdded": "0001-01-01T00:00:00",
            "dateModified": "0001-01-01T00:00:00",
            "timeLog": null,
            "timelogs": [
                {
                    "timelogID": 1,
                    "worklogID": 1,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-06-29T09:00:00",
                    "actualWorkTimeEnd": "2019-06-29T12:00:00",
                    "totalWorkTime": 3,
                    "worklog": null
                },
                {
                    "timelogID": 2,
                    "worklogID": 1,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-06-29T13:00:00",
                    "actualWorkTimeEnd": "2019-06-29T18:30:00",
                    "totalWorkTime": 5.5,
                    "worklog": null
                }
            ]
        },
        {
            "worklogID": 2,
            "projectID": 4,
            "userID": 1,
            "date": "0001-01-01T00:00:00",
            "estimateWorkTime": 0,
            "features": "Android",
            "projectTitle": "Online Ticket Booking",
            "fullName": "Faseela A",
            "address": "Aran Villa",
            "actualWorkTimeStart": "0001-01-01T00:00:00",
            "actualWorkTimeEnd": "0001-01-01T00:00:00",
            "totalWorkTime": 0,
            "dateAdded": "0001-01-01T00:00:00",
            "dateModified": "0001-01-01T00:00:00",
            "timelogs": [
                {
                    "timelogID": 3,
                    "worklogID": 2,
                    "userID": 1,
                    "actualWorkTimeStart": "2019-06-29T09:30:00",
                    "actualWorkTimeEnd": "2019-06-29T12:30:00",
                    "totalWorkTime": 3,
                },
                {
                    "timelogID": 4,
                    "worklogID": 2,
                    "userID": 1,
                    "actualWorkTimeStart": "2019-06-29T13:30:00",
                    "actualWorkTimeEnd": "2019-06-29T19:30:00",
                    "totalWorkTime": 6,
                }
            ]
        },
        {
            "worklogID": 4,
            "projectID": 7,
            "userID": 2,
            "date": "2019-06-05T00:00:00",
            "estimateWorkTime": 6,
            "features": "Android",
            "projectTitle": "Swiggy",
            "fullName": "Amal R",
            "address": "Raman Villa",
            "actualWorkTimeStart": "2019-06-05T00:00:00",
            "actualWorkTimeEnd": "2019-06-05T00:00:00",
            "totalWorkTime": 0,
            "dateAdded": "2019-06-05T00:00:00",
            "dateModified": "2019-06-05T00:00:00",
            "timelogs": [
                {
                    "timelogID": 5,
                    "worklogID": 4,
                    "userID": 7,
                    "actualWorkTimeStart": "2019-07-01T10:05:00",
                    "actualWorkTimeEnd": "2019-07-01T18:30:00",
                    "totalWorkTime": 8.4166666666666661,
                    "worklog": null
                },
                {
                    "timelogID": 6,
                    "worklogID": 4,
                    "userID": 7,
                    "actualWorkTimeStart": "2019-07-01T19:00:00",
                    "actualWorkTimeEnd": "2019-07-01T21:30:00",
                    "totalWorkTime": 2.5,
                    "worklog": null
                }
            ]
        }
    ]
}
```

```
   getallworklogs?start=0&limit=10&projectid=9&worklogid=7

```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid  Id |
| Message | ExistingUsers |Successfully loaded |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully loaded.",
    "data": [
        {
            "worklogID": 7,
            "projectID": 9,
            "userID": 7,
            "date": "0001-01-01T00:00:00",
            "estimateWorkTime": 0,
            "features": "Android",
            "projectTitle": "Flood Mapping",
            "fullName": "Adham S",
            "address": "Star Villa",
            "actualWorkTimeStart": "0001-01-01T00:00:00",
            "actualWorkTimeEnd": "0001-01-01T00:00:00",
            "totalWorkTime": 0,
            "dateAdded": "0001-01-01T00:00:00",
            "dateModified": "0001-01-01T00:00:00",
            "timeLog": null,
            "timelogs": [
                {
                    "timelogID": 7,
                    "worklogID": 7,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-07-02T08:30:00",
                    "actualWorkTimeEnd": "2019-07-02T09:00:00",
                    "totalWorkTime": 0.5,
                    "worklog": null
                },
                {
                    "timelogID": 8,
                    "worklogID": 7,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-07-02T10:30:00",
                    "actualWorkTimeEnd": "2019-07-02T12:00:00",
                    "totalWorkTime": 1.5,
                    "worklog": null
                },
                {
                    "timelogID": 9,
                    "worklogID": 7,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-07-02T12:45:00",
                    "actualWorkTimeEnd": "2019-07-02T15:30:00",
                    "totalWorkTime": 2.75,
                    "worklog": null
                },
                {
                    "timelogID": 10,
                    "worklogID": 7,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-07-02T16:00:00",
                    "actualWorkTimeEnd": "2019-07-02T17:30:00",
                    "totalWorkTime": 1.5,
                    "worklog": null
                },
                {
                    "timelogID": 11,
                    "worklogID": 7,
                    "userID": 0,
                    "actualWorkTimeStart": "2019-07-02T17:30:00",
                    "actualWorkTimeEnd": "2019-07-02T18:30:00",
                    "totalWorkTime": 1,
                    "worklog": null
                }
            ]
        }
    ]
}
```
