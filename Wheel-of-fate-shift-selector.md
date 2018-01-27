Welcome visitor,

# The task

Create a mechanism of random selection of emplyees/engineers to cover two half-shifts per day with two several constrains and assumptions:

* within two weeks (excluding weekends) every Engineer must have completed 2 shifts.
* an engineer cannot have both shifts at the same day or any of consecutive days within the period
* we assume there are 10 engineers available

# The solution

## Technical platform

The actual methodology, programming language or framework was not specified, so I went with PHP using Laravel 5.5 framework for the backend services and JQuery/UI supported frontend presentation.

## Deliverables

* API server
* Frontend interface

## Server side wheel engine or frontend interface?

Again, nothing was specified, so the system delivered provides both methods.

## Security and authentication
TODO, it was not the primary scope of this task, so the API currently has not security or authnentication implemented. Laravel however has a built in authentication using Passport so if needed it is easily extended. 



## API 

### Employee list
**Purpose**
 
Fetching the employee list i.e. for purpose of presentation of the information, not used in demo app as demo app uses information from aggregated API call that includes employee list.
**Call**
 
http://{server}/api/employees 

**Sample return**

`{"employees":[{"id":1,"name":"Peter","preferred_shift":1},{"id":2,"name":"Marina","preferred_shift":1},{"id":3,"name":"Mark","preferred_shift":1},{"id":4,"name":"Valdemort","preferred_shift":1},{"id":5,"name":"Sybill","preferred_shift":1},{"id":6,"name":"Augustus","preferred_shift":1},{"id":7,"name":"Andree","preferred_shift":1},{"id":8,"name":"Maria","preferred_shift":1},{"id":9,"name":"Abigail","preferred_shift":1},{"id":10,"name":"Ivan","preferred_shift":1}]}`

### Fetch schedule

**Call**

http://{server}/api/schedule/{yyyy-mm-dd}
http://{server}/api/schedule

**Purpose**

Fetching a schedule calendar data. In case a date is entered it will return schedule for that period, in case no date is given it will use today to fetch current active schedule.

**Sample return**

`{"status":"ok","data":{"period":{"start":"2018-04-23","end":"2018-05-06","week":17,"year":"2018","calendar":["2018-04-23","2018-04-24","2018-04-25","2018-04-26","2018-04-27","2018-04-30","2018-05-01","2018-05-02","2018-05-03","2018-05-04"]},"used":{"2018-04-23":2,"2018-04-24":2,"2018-04-25":2,"2018-04-26":2,"2018-04-27":2,"2018-04-30":2,"2018-05-01":2,"2018-05-02":2,"2018-05-03":2,"2018-05-04":2},"schedules":[{"schedule_date":"2018-04-23","shift":2,"employee_id":2,"employee":{"id":2,"name":"Marina","preferred_shift":1}},{"schedule_date":"2018-04-23","shift":1,"employee_id":3,"employee":{"id":3,"name":"Mark","preferred_shift":1}},{"schedule_date":"2018-04-24","shift":1,"employee_id":9,"employee":{"id":9,"name":"Abigail","preferred_shift":1}},{"schedule_date":"2018-04-24","shift":2,"employee_id":6,"employee":{"id":6,"name":"Augustus","preferred_shift":1}},{"schedule_date":"2018-04-25","shift":1,"employee_id":7,"employee":{"id":7,"name":"Andree","preferred_shift":1}},{"schedule_date":"2018-04-25","shift":2,"employee_id":8,"employee":{"id":8,"name":"Maria","preferred_shift":1}},{"schedule_date":"2018-04-26","shift":1,"employee_id":4,"employee":{"id":4,"name":"Valdemort","preferred_shift":1}},{"schedule_date":"2018-04-26","shift":2,"employee_id":9,"employee":{"id":9,"name":"Abigail","preferred_shift":1}},{"schedule_date":"2018-04-27","shift":1,"employee_id":8,"employee":{"id":8,"name":"Maria","preferred_shift":1}},{"schedule_date":"2018-04-27","shift":2,"employee_id":5,"employee":{"id":5,"name":"Sybill","preferred_shift":1}},{"schedule_date":"2018-04-30","shift":1,"employee_id":4,"employee":{"id":4,"name":"Valdemort","preferred_shift":1}},{"schedule_date":"2018-04-30","shift":2,"employee_id":5,"employee":{"id":5,"name":"Sybill","preferred_shift":1}},{"schedule_date":"2018-05-01","shift":1,"employee_id":7,"employee":{"id":7,"name":"Andree","preferred_shift":1}},{"schedule_date":"2018-05-01","shift":2,"employee_id":10,"employee":{"id":10,"name":"Ivan","preferred_shift":1}},{"schedule_date":"2018-05-02","shift":1,"employee_id":6,"employee":{"id":6,"name":"Augustus","preferred_shift":1}},{"schedule_date":"2018-05-02","shift":2,"employee_id":1,"employee":{"id":1,"name":"Peter","preferred_shift":1}},{"schedule_date":"2018-05-03","shift":1,"employee_id":2,"employee":{"id":2,"name":"Marina","preferred_shift":1}},{"schedule_date":"2018-05-03","shift":2,"employee_id":10,"employee":{"id":10,"name":"Ivan","preferred_shift":1}},{"schedule_date":"2018-05-04","shift":2,"employee_id":3,"employee":{"id":3,"name":"Mark","preferred_shift":1}},{"schedule_date":"2018-05-04","shift":1,"employee_id":1,"employee":{"id":1,"name":"Peter","preferred_shift":1}}]}}`

### Server side draw

**Call**

http://{server}/api/random_schedule/{yyyy-mm-dd}

**Purpose**

If you to automatically draw the period you can just enter any date within the period and system will autogenerate random schedule. To remove need for additional api call, internal call to schedule is done results returned.

**Sample return**

`{"status":"ok","data":{"period":{"start":"2018-04-23","end":"2018-05-06","week":17,"year":"2018","calendar":["2018-04-23","2018-04-24","2018-04-25","2018-04-26","2018-04-27","2018-04-30","2018-05-01","2018-05-02","2018-05-03","2018-05-04"]},"used":{"2018-04-23":2,"2018-04-24":2,"2018-04-25":2,"2018-04-26":2,"2018-04-27":2,"2018-04-30":2,"2018-05-01":2,"2018-05-02":2,"2018-05-03":2,"2018-05-04":2},"schedules":[{"schedule_date":"2018-04-23","shift":2,"employee_id":2,"employee":{"id":2,"name":"Marina","preferred_shift":1}},{"schedule_date":"2018-04-23","shift":1,"employee_id":3,"employee":{"id":3,"name":"Mark","preferred_shift":1}},{"schedule_date":"2018-04-24","shift":1,"employee_id":9,"employee":{"id":9,"name":"Abigail","preferred_shift":1}},{"schedule_date":"2018-04-24","shift":2,"employee_id":6,"employee":{"id":6,"name":"Augustus","preferred_shift":1}},{"schedule_date":"2018-04-25","shift":1,"employee_id":7,"employee":{"id":7,"name":"Andree","preferred_shift":1}},{"schedule_date":"2018-04-25","shift":2,"employee_id":8,"employee":{"id":8,"name":"Maria","preferred_shift":1}},{"schedule_date":"2018-04-26","shift":1,"employee_id":4,"employee":{"id":4,"name":"Valdemort","preferred_shift":1}},{"schedule_date":"2018-04-26","shift":2,"employee_id":9,"employee":{"id":9,"name":"Abigail","preferred_shift":1}},{"schedule_date":"2018-04-27","shift":1,"employee_id":8,"employee":{"id":8,"name":"Maria","preferred_shift":1}},{"schedule_date":"2018-04-27","shift":2,"employee_id":5,"employee":{"id":5,"name":"Sybill","preferred_shift":1}},{"schedule_date":"2018-04-30","shift":1,"employee_id":4,"employee":{"id":4,"name":"Valdemort","preferred_shift":1}},{"schedule_date":"2018-04-30","shift":2,"employee_id":5,"employee":{"id":5,"name":"Sybill","preferred_shift":1}},{"schedule_date":"2018-05-01","shift":1,"employee_id":7,"employee":{"id":7,"name":"Andree","preferred_shift":1}},{"schedule_date":"2018-05-01","shift":2,"employee_id":10,"employee":{"id":10,"name":"Ivan","preferred_shift":1}},{"schedule_date":"2018-05-02","shift":1,"employee_id":6,"employee":{"id":6,"name":"Augustus","preferred_shift":1}},{"schedule_date":"2018-05-02","shift":2,"employee_id":1,"employee":{"id":1,"name":"Peter","preferred_shift":1}},{"schedule_date":"2018-05-03","shift":1,"employee_id":2,"employee":{"id":2,"name":"Marina","preferred_shift":1}},{"schedule_date":"2018-05-03","shift":2,"employee_id":10,"employee":{"id":10,"name":"Ivan","preferred_shift":1}},{"schedule_date":"2018-05-04","shift":2,"employee_id":3,"employee":{"id":3,"name":"Mark","preferred_shift":1}},{"schedule_date":"2018-05-04","shift":1,"employee_id":1,"employee":{"id":1,"name":"Peter","preferred_shift":1}}]}}`

### Get available employees

**Call**

api/get_available_employees/{date}/{shift}  

**Purpose**

Fetching list of employees available on that the given date for the given shift. System will calculate based on current configuration the available list of employees for that particular shift given in calculation the currently laid out schedule.

**Sample response**

{"status":"ok","data":{"employees":[{"id":2,"name":"Marina","preferred_shift":1},{"id":3,"name":"Mark","preferred_shift":1},{"id":5,"name":"Sybill","preferred_shift":1}]}

### Schedule employee

**Call**

http://{server}/api/schedule_employee/{date}/{shift}/{employee_id}  

**Purpose**

Registering single employee schedule for the selected date and shift

**Sample response**

{"status":"ok","data":{"employees":[{"id":2,"name":"Marina","preferred_shift":1},{"id":3,"name":"Mark","preferred_shift":1},{"id":5,"name":"Sybill","preferred_shift":1}]}

### Un-Schedule employee

**Call**

http://{server}/api/un_schedule_employee/{date}/{shift}/{employee_id}  

**Purpose**

Un-Registering single employee schedule for the selected date and shift

**Sample response**

{"status":"ok","data":[]}
