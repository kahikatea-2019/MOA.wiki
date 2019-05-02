### This is a guide - if you feel changes are needed please speak to a product owner.  
### Details of seed information below.


***

### Users

id | first_name | last_name | email | hash | role
---|------|---------|------ |------|------
1  | Jane | Doe     | janedoe@mail.com | #   | facilitator
2  | John | Doe     | johndoe@mail.com |#   | student

### Cohorts

id | name      | year | campus
---|-----------|------|------
1  | Kahikatea  | 2019 | Auckland

### Students

id | user_id | cohort_id |
---|---------|-----------|
1  |    2    |     1     |


### Assessments

id | module_id  | title | description | week_day
---|------------|-------|-------------|---------
1 | 1 | 1. Use Git and terminal commands to manage a code base | desc | weekday
2 | 1 | 2. Use npm to manage library dependencies | desc | weekday
3 | 1 | 3. Create well structured and tested code using JavaScript ES6 | desc | weekday
4 | 1 | 4. Design, build and use a relational database to persist data | desc | weekday
5 | 1 | 5. Create code which reads and writes to the filesystem | desc | weekday
6 | 1 | 6. Build a Command Line Interface tool | desc | weekday
7 | 2 | 1. Produce and deploy a tested HTTP server with a restful JSON API | desc | weekday
8 | 2 | 2. Create both server and client code that consumes a HTTP API | desc | weekday
9 | 2 | 3. Create a rich client application using React and Redux | desc| weekday
10 | 2 | 4. Create a responsive website using HTML and CSS | desc | weekday
11 | 2 | 5. Use routing libraries to manage large client and server code bases| desc | weekday
12 | 2 | 6. Secure a web application using Authentication libraries | desc | weekday
13 | 3 | 1. Manage a programming team using agile management techniques | desc | weekday
14 | 3 | 2. Give and receive constructive feedback to/from team mates | desc | weekday
15 | 3 | 3. Present a technical project to a non-technical audience | desc | weekday
16 | 3 | 4. Research a novel technology and teach it to others | desc | weekday
17 | 3 | 5. Deliver a code review and provide technical feedback| desc | weekday
18 | 3 | 6. Review a presentation and provide meaningful feedback | desc | weekday
19 | 4 | 1. Create and follow a self-directed learning and personal development plan | desc | weekday 
20 | 4 | 2. Practice attentive listening and intentional clarifying questions | desc | weekday 
21 | 4 | 3. Display inclusive and supportive behaviour towards all team mates | desc | weekday  
22 | 4 | 4. Resolve interpersonal conflict in a technical project | desc | weekday
23 | 4 | 5. Hold a difficult conversation | desc | weekday
24 | 4 | 6. Actively contribute to creating a productive and inclusive team culture | desc | weekday  
### Students_Assessments

id | student_id  | assessment_id | status_id | evidence | date_modified
---|-------------|---------------|-----------|----------|--------------
1 | 1 | 1 | 4 | evidence | date
1 | 1 | 2 | 2 | evidence | date  
1 | 1 | 3 | 2 | evidence | date  
1 | 1 | 4 | 1 | evidence | date   

### Modules

id | title
---|-----
1 | Module 1: Core Programming
2 | Module 2: Web development
3 | Module 3: Teamwork & Leadership
4 | Module 4: Human Skills  

### Exercises

id | assessment_id | title | link
---|---------------|-------|------
1 | 1 | taxonomic-routing | https://github.com/dev-academy-challenges/taxonomic-routing
2 | 2 | knex-relationship-stories | https://github.com/dev-academy-challenges/knex-relationships-stories
3 | 3 | jwt-auth | https://github.com/dev-academy-challenges/jwt-auth 
4 | 4 | knex-relationship-stories | https://github.com/dev-academy-challenges/knex-relationships-stories
5 | 5 | pupparazzi | https://github.com/dev-academy-challenges/pupparazzi
6 | 6 | ascii-art-reader | https://github.com/dev-academy-challenges/ascii-art-reader
7 | 7 | sweet-as-beers | https://github.com/dev-academy-challenges/sweet-as-beers
8 | 8 | react-to-web-api | https://github.com/dev-academy-challenges/react-to-web-api
9 | 9 | external api
10 | 10 | whole cohort project 
11 | 11 | whole cohort project 
12 | 12 | async-redux-stories | https://github.com/dev-academy-challenges/async-redux-stories
13 | 13 | jwt-auth | https://github.com/dev-academy-challenges/jwt-auth
14 | 14 | group projects
15 | 15 | group projects
16 | 16 | final project presentations
17 | 17 | lightning-talks | https://github.com/dev-academy-challenges/lightning-talks
18 | 18 | final projects
19 | 19 | lightning-talks | https://github.com/dev-academy-challenges/lightning-talks
20 | 20 | observation
21 | 21 | observation
22 | 22 | observation
23 | 23 | deep dive with human skills facilitator
24 | 24 | observation


### Statuses

id | name
---|------
1 | not started
2 | in progress
3 | awaiting review
4 | complete

