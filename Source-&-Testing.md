# Backend

## Controllers
Files to look for are:
* app/Http/Controllers/EmployeeController 

not much in it just a method to get all employees

* app/Http/Controllers/ScheduleController

The main logic is there for all API calls + helper functions

## Models

Only two modes are used

* app/Models/Employee
* app/Models/Schedule

Since Eloquent is very loose on model definition you will not find much in there, go to 

* database/migrations/ - table definitions
* database/seeds/ - initial data for employees

## Frontend

All code is located in public/

the app actual app code is in wheel.js

## Testing

Look in

* tests/Feature/

there are two test files, main test file is however ScheduleControllerTest



