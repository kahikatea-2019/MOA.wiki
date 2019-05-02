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
  
### GET /assessments/:id  
Returns the individual assessment and form for evidence:
```js
[
    {
        "id": 1,
        "module_id": 1,
        "title": "1. Use Git and terminal commands to manage a code base",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "student_id": 1,
        "assessment_id": 1,
        "status_id": 4,
        "evidence": "evidence",
        "date_modified": "2019-02-24 22:55:20"
    }
]
```

### PUT /assessments/:id  
Updates assessment evidence information in the database:

Expected PUT request(JSON) from client (note: studentId is an integer):
```js
{ 
"evidence": "new evidence",
"date": "2019-01-23 09:30:05",
"studentId": 3 
}
```
Expected response to client (JSON):
```
{
    "notice": "Evidence has been updated!"
}
```

postman PUT request:

![https://i.ibb.co/G0P94J0/Postman-json-body.png](https://i.ibb.co/G0P94J0/Postman-json-body.png)


This should update the 'student_assessments'
database
![https://i.ibb.co/7QPGM5g/DB.png](https://i.ibb.co/7QPGM5g/DB.png)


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
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 1,
        "exerciseTitle": "https://github.com/dev-academy-challenges/taxonomic-routing"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 2,
        "assessmentsTitle": "2. Use npm to manage library dependencies",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 2,
        "exerciseTitle": "https://github.com/dev-academy-challenges/knex-relationships-stories"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 3,
        "assessmentsTitle": "3. Create well structured and tested code using JavaScript ES6",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 3,
        "exerciseTitle": "https://github.com/dev-academy-challenges/jwt-auth"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 4,
        "assessmentsTitle": "4. Design, build and use a relational database to persist data",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 4,
        "exerciseTitle": "https://github.com/dev-academy-challenges/knex-relationships-stories"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 5,
        "assessmentsTitle": "5. Create code which reads and writes to the filesystem",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 5,
        "exerciseTitle": "https://github.com/dev-academy-challenges/pupparazzi"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 6,
        "assessmentsTitle": "6. Build a Command Line Interface tool",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 6,
        "exerciseTitle": "https://github.com/dev-academy-challenges/ascii-art-reader"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 7,
        "assessmentsTitle": "1. Produce and deploy a tested HTTP server with a restful JSON API",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 7,
        "exerciseTitle": "https://github.com/dev-academy-challenges/sweet-as-beers"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 8,
        "assessmentsTitle": "2. Create both server and client code that consumes a HTTP API",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 8,
        "exerciseTitle": "https://github.com/dev-academy-challenges/react-to-web-api"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 9,
        "assessmentsTitle": "3. Create a rich client application using React and Redux",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 9,
        "exerciseTitle": "external api"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 10,
        "assessmentsTitle": "4. Create a responsive website using HTML and CSS",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 10,
        "exerciseTitle": "whole cohort project"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 11,
        "assessmentsTitle": "5. Use routing libraries to manage large client and server code bases",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 11,
        "exerciseTitle": "whole cohort project"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 12,
        "assessmentsTitle": "6. Secure a web application using Authentication libraries",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 12,
        "exerciseTitle": "https://github.com/dev-academy-challenges/async-redux-stories"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 13,
        "assessmentsTitle": "1. Manage a programming team using agile management techniques",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 13,
        "exerciseTitle": "https://github.com/dev-academy-challenges/jwt-auth"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 14,
        "assessmentsTitle": "2. Give and receive constructive feedback to/from team mates",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 14,
        "exerciseTitle": "group projects"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 15,
        "assessmentsTitle": "3. Present a technical project to a non-technical audience",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 15,
        "exerciseTitle": "group projects"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 16,
        "assessmentsTitle": "4. Research a novel technology and teach it to others",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 16,
        "exerciseTitle": "final project presentations"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 17,
        "assessmentsTitle": "5. Deliver a code review and provide technical feedback",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 17,
        "exerciseTitle": "https://github.com/dev-academy-challenges/lightning-talks"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 18,
        "assessmentsTitle": "6. Review a presentation and provide meaningful feedback",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 18,
        "exerciseTitle": "final projects"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 19,
        "assessmentsTitle": "1. Create and follow a self-directed learning and personal development plan",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 19,
        "exerciseTitle": "https://github.com/dev-academy-challenges/lightning-talks"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 20,
        "assessmentsTitle": "2. Practice attentive listening and intentional clarifying questions",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 20,
        "exerciseTitle": "observation"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 21,
        "assessmentsTitle": "3. Display inclusive and supportive behaviour towards all team mates",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 21,
        "exerciseTitle": "observation"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 22,
        "assessmentsTitle": "4. Resolve interpersonal conflict in a technical project",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 22,
        "exerciseTitle": "observation"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 23,
        "assessmentsTitle": "5. Hold a difficult conversation",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 23,
        "exerciseTitle": "deep dive with human skills facilitator"
    },
    {
        "moduleId": 1,
        "moduleTitle": "Module 1: Core Programming",
        "assessmentsId": 24,
        "assessmentsTitle": "6. Actively contribute to creating a productive and inclusive team culture",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "exerciseId": 24,
        "exerciseTitle": "observation"
    }
]
```  

## 🔐 Auth Routes 🔐
  
All routes prefixed with `/api/v1/auth`     

### POST /signin
Sends user sign in information:
```js
{ 
    "name": "joe",
    "surname":"blogs",
    "password":"1234"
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
    "name": "joe",
    "surname":"blogs",
    "role": "123",
    "password":"1234"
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