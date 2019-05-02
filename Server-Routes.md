**GET /**  
Gets the bundle. All other non-api routes also return the bundle.

***

## 📚 Students Dashboard View 📚

### GET /students/:id
Receives the studentId and returns the assessment statuses for the given student:
```js
// example return from postman here
[
    {
        "studentId": 42,
        "assessmentId": 1,
        "status_id": 4,
        "evidence": "link to student's branch",
        "dateModified": "2019-02-24 22:55:20"      
    },
    // ... Return status for each assessment
]
```
  
## 📝 Individual Assessment View 📝

### PUT /assessments/:id
Updates this student's assessment data:

Expected body of PUT request from client:
```js
{
  "studentId": 42
  "evidence": "new evidence",
  "date": "2019-01-23 09:30:05",
}
```
Expected response to client (JSON):
```js
{
  "notice": "Evidence has been updated!"
}
```

## Other Assessment Routes  

### GET /assessments  
Returns all the assessment data
```js
[
  {
    "moduleId": 1,
    "moduleTitle": "Module 1: Core Programming",
    "assessmentsId": 1,
    "assessmentsTitle": "1. Use Git and terminal commands to manage a code base",
    "description": "desc",
    "exerciseId": 1,
    "exerciseTitle": "taxonomic-routing",
    "exerciseLink": "https://github.com/dev-academy-challenges/taxonomic-routing"
  },
  {
    "moduleId": 1,
    "moduleTitle": "Module 1: Core Programming",
    "assessmentsId": 2,
    "assessmentsTitle": "2. Use npm to manage library dependencies",
    "description": "desc",
    "exerciseId": 2,
    "exerciseTitle": "knex-relationship-stories",
    "exerciseLink": "https://github.com/dev-academy-challenges/knex-relationships-stories"
  },
  {
    "moduleId": 1,
    "moduleTitle": "Module 1: Core Programming",
    "assessmentsId": 3,
    "assessmentsTitle": "3. Create well structured and tested code using JavaScript ES6",
    "description": "desc",
    "exerciseId": 3,
    "exerciseTitle": "jwt-auth",
    "exerciseLink": "https://github.com/dev-academy-challenges/jwt-auth"
  },
  // Return data for each assessment
]
```

## 🔐 Auth Routes 🔐
  
All routes prefixed with `/api/v1/auth`     

### POST /signin
Sends user sign in information:
```js
{ 
    "email": "joe@blogs.com",
    "password": "1234"
}
```  
Success returns:
```js
{
    "ok": true,
    "message": "Authentication successful.",
    "userId": 3,
    "token": 
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiaWF0IjoxNTUxMDY1NzM1LCJleHAiOjE1NTExNTIxMzV9.iesrC6F5pqDnSKR9xlbC4YepnpCI89Aug6iiC2WGjx0"
}
```
Fail returns:
```js
{
    "errorType": "INVALID_CREDENTIALS" // or similar
}
```

### POST /register  
Creates user registration information in the database:
```js
{
    "firstName": "joe",
    "lastName": "blogs",
    "email": "joe@blogs.com",
    "password":"1234",
    "role": "student",
    "cohort": "kahikatea"
    
}
```
Success returns:
```js
{
    "ok": true,
    "message": "Authentication successful.",
    "userId": 3,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiaWF0IjoxNTUxMDY1NzE3LCJleHAiOjE1NTExNTIxMTd9.BJ2NgDcOmbDmxtRUc-6y1JHfjjn3qcGaCVY5VDGduJA"
}
```
Fail returns:
```js
{
    "ok": false,
    "message": "User already exists." // or similar
}
```

## Cohort Routes

### GET /cohorts/:id

Returns specific cohort by cohort id
```js
{
    "id": 1,
    "name": "Kahikatea",
    "year": 2019,
    "campus": "Auckland"
}
```

### GET /cohorts
Returns all cohorts in an array. Currently only returning name and year of each cohort.
```js
[
    {
        "name": "Kahikatea",
        "year": 2019
    }
]
```