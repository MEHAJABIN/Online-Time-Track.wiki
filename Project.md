## A. POST/project
It is request to add project title to the project using project title.

#### Body
```json
{
     "ProjectTitle":"Online Booking"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Project Id |
| Message | null | Successfully Uploaded |


#### Sample Response
```json
{
   
  
    "status": true,
    "message": "Successfully uploaded.",
    "data": {
        "projectID": 11,
        "projectTitle": "Online Booking"
    }

}
```



## B. GET/GetById
It is request to get a project by ExistingId in Project.


```
     getbyid?id=2

```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Project Id |
| Message | ExistingProject | Successfully loaded |


#### Sample Response
```json
{
   
    
    "status": true,
    "message": "Successfully loaded.",
    "data": {
        "projectID": 2,
        "projectTitle": "Online Ticket Booking"
    }
}
```



## C. PUT/UpdateProject
It is request to Update a project by ExistingId in Project.


#### Body
```json
{
     "ProjectID":"2",
     "ProjectTitle":"Online Air Tickets"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Project Id |
| Message | ExistingProject | Successfully Updated |


#### Sample Response
```json
{
   
    
    "status": true,
    "message": "Successfully updated.",
    "data": {
        "projectID": 2,
        "projectTitle": "Online Air Tickets"
    }
}
```



## D. DELETE/DeleteProject
It is request to Delete a project by ExistingId in Project.


#### Body
```json
{
     "ProjectID":"2",
     "ProjectTitle":"Online Air Tickets"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Project Id |
| Message | ExistingProject | Successfully Deleted |


#### Sample Response
```json
{
   
    
    "status": true,
    "message": "Successfully Deleted.",
    "data": {
        "projectID": 2,
        "projectTitle": "Online Air Tickets"
    }
}
```

## E. GET/GetAllProjects
It is request to get all projects by ExistingId in Project

```
   getallprojects?start=0&limit=4
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid  Id |
| Message | Projects |Successfully loaded |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully loaded",
    "data": [
        {
            "projectID": 1,
            "projectTitle": "Adhin"
        },
        {
            "projectID": 2,
            "projectTitle": "Feebak"
        },
        {
            "projectID": 3,
            "projectTitle": "SpotMyCourt"
        },
        {
            "projectID": 4,
            "projectTitle": "Online Ticket Booking"
        }
    ]
}


```


