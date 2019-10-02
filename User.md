## A. POST/ register
It is request to register and login a user using FullName,Address,Dob,Age,Gender,ContactNumber,Email,Username and Password.
	
#### Body
```json
{
       "FullName":"Ankit A",
	"Address":"Alukka H",
	"Age":26,
	"Dob":"1992-05-02  06:30:00",
	"Gender":"Male",
	"ContactNumber":"8545759656",
	"Email":"ankit@gmail.com",
	"Username":"ankit123",
	"Password":"ankit12345"
	
}
```


### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid user data |
| Message | User | Successfully registered |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully registered.",
    "data": 
   {
     
    "userID": 1,
    "fullName": "Ankit A",
    "address": "Alukka H",
    "dob": "1992-05-02T06:30:00",
    "gender": "Male",
    "age": 26,
    "contactNumber": "8545759656",
    "username": "ankit123",
     "passwordKey": null,
     "password": null,
   }
}

```
    

## B. POST/ authenticate
It is request to authenticate the user using username and password.

#### Body
```json
{
	"Username":"ankit123",
	"Password":"ankit12345"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| BadRequest | null | Username or password is incorrect |
| Ok | User | Success |

#### Sample Response
```json
{
    "id": 1,
    "username": "ankit123",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6IjEiLCJuYmYiOjE1NjA0MjIwNTgsImV4cCI6MTU2MTAyNjg1OCwiaWF0IjoxNTYwNDIyMDU4fQ.Xjda6npqsS5SaFDmh2AwCXi4JzmIO5XGys2uEayBtrw"
}
```

## C. GET/GetById
It is request to get a user by ExistingId in User

```
   getbyid?id=1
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
        "userID": 1,
        "fullName": "Ankit A",
        "address": "Alukka H",
        "dob": "1992-05-02T06:30:00",
        "gender": "Male",
        "age": 26,
        "contactNumber": "8545759656",
        "username": "ankit123",
        "email": "ankit@gmail.com",
        "token": null
     }
}
```



## D. PUT/RegisterdUsers
It is request to edit and update a user by ExistingId in User

#### Body
```json
{
        "UserID":"1",
	"FullName":"Ankit A",
	"Address":"Ammu H",
	"Age":26,
	"Dob":"1992-05-02  06:30:00",
	"Gender":"Male",
	"ContactNumber":"8545759656",
	"Email":"ankit@gmail.com",
	"Username":"ankit123",
	"Password":"ankit12345"
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid User Id |
| Message | ExistingUser |Successfully updated |

#### Sample Response
```json
{
     "status": true,
    "message": "Successfully updated.",
    "data": {
        "userID": 1,
        "fullName": "Ankit A",
        "address": "Ammu H",
        "dob": "1992-05-02T06:30:00",
        "gender": "Male",
        "age": 26,
        "contactNumber": "8545759656",
        "username": "ankit123",
        "passwordKey": null,
        "password": "ankit12345",
        "email": "ankit@gmail.com",
        "token": null
    }
}
```


## E. DELETE/RegisterdUser
It is request to delete a user by ExistingId in User

#### Body
```json
{
        "UserID":"4"
	
}
```
### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid User Id |
| Message | ExistingUser |Successfully deleted |

#### Sample Response
```json
{
     "status": true,
    "message": "Successfully deleted.",
    "data": {
        "userID": 4,
        "fullName": "Vyshakh A",
        "address": "Ammu H",
        "dob": "1993-03-02T08:30:00",
        "gender": "Male",
        "age": 26,
        "contactNumber": "9562487562",
        "username": "Vysh123",
        "passwordKey": null,
        "email": "ankit@gmail.com",
        "token": null
    }
}
```

## F. GET/GetAllUsers
It is request to get all user by ExistingId in User

```
   getallusers?start=0&limit=3
```

### Responses
| Response | Data | Message|
| :--- | :--- | :--- |
| Message | null | Please provide valid User Id |
| Message | ExistingUsers |Successfully loaded |

#### Sample Response
```json
{
    "status": true,
    "message": "Successfully loaded .",
      "data": [
        {
            "userID": 1,
            "fullName": "Faseela A",
            "address": "Aran Villa",
            "dob": "1993-01-01T19:00:00",
            "gender": "Female",
            "age": 26,
            "contactNumber": "7548562314",
            "email": "fasi@gmail.com",
            "username": "faseela45",
            "token": null
        },

   {
            "userID": 2,
            "fullName": "Amal R",
            "address": "Raman Villa",
            "dob": "1990-04-19T08:00:00",
            "gender": "Male",
            "age": 28,
            "contactNumber": "7548562155",
            "email": "amal@gmail.com",
            "token": null
        },

      {
            "userID": 3,
            "fullName": "Athul M",
            "address": "Mangalath H",
            "dob": "1994-05-04T05:00:00",
            "gender": "Male",
            "age": 25,
            "contactNumber": "8547562155",
            "email": "athulm@gmail.com",
            "username": "athul004",
            "token": null
        }    
    ]
}


```







