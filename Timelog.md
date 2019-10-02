## A. POST/Timelog

It is request to add timelogs to the timelog using multiple entries of actualworktimestart and totalworktimeend, 
it also give a totalworktime of a particular user from worklogs 

#### Body
```json
{
     "WorklogID":"7",
     "ActualWorkTimeStart":"17:30:00",
     "ActualWorkTimeEnd":"18:30:00"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid WorklogId |
| Message | null | Successfully Uploaded |


#### Sample Response
```json
{
     "status": true,
     "message": "Successfully uploaded.",
     "data": [{ 
     "TimelogID":"9",
     "WorklogID":"7",
     "ActualWorkTimeStart":"17:30:00",
     "ActualWorkTimeEnd":"18:30:00",
     "TotalWorkTime" : 1.5
   }]
}
```



## B. GET/GetById
It is request to get a timelog by ExistingId in timelog.


```
   getbyid?id=9

```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Timelog Id |
| Message | ExistingProject | Successfully loaded |


#### Sample Response
```json
{
   
      "status": true,
     "message": "Successfully loaded.",
     "data": [{ 
     "TimelogID":"9",
     "WorklogID":"7",
     "ActualWorkTimeStart":"17:30:00",
     "ActualWorkTimeEnd":"18:30:00",
     "TotalWorkTime" : 1.5
   }]
}
```



## C. PUT/UpdateTimelog
It is request to Update a particular timelog by ExistingId in Timelog.


#### Body
```json
{
     "WorklogID":"7",
     "ActualWorkTimeStart":"17:30:00",
     "ActualWorkTimeEnd":"18:30:00"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Timelog Id |
| Message | ExistingProject | Successfully Updated |


#### Sample Response
```json
{
   
    
    "status": true,
    "message": "Successfully updated.",
    "data": [{ 
    "TimelogID":"9",
    "WorklogID":"7",
    "ActualWorkTimeStart":"16:30:00",
    "ActualWorkTimeEnd":"18:30:00",
    "TotalWorkTime" : 2.5
   }]

}
```
   
       
    



## D. DELETE/DeleteTimelog
It is request to Delete a timelog by ExistingId in Timelog.


#### Body
```json
{
    "TimelogID":"9"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid Timelog Id |
| Message | ExistingTimelog | Successfully deleted |


#### Sample Response
```json
{
   
    
     "status": true,
    "message": "Successfully deleted.",
    "data": [{ 
    "TimelogID":"9",
    "WorklogID":"7",
    "ActualWorkTimeStart":"16:30:00",
    "ActualWorkTimeEnd":"18:30:00",
    "TotalWorkTime" : 2.5
   }]
}
```


