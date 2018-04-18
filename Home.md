# Welcome to the electronic-timesheet-back-end wiki!

## 1. How to run
1. [Make a fork project ](https://github.com/duarterafael/electronic-timesheet-back-end/network/members/) ([If you do not know how to make a project fork click here](https://guides.github.com/activities/forking/)).
2. Import maven project in Eclipse or another IDE preference ([If you do not know how to import maven project click here](https://www.youtube.com/watch?v=BlkgrXb3L0c)).
3. Install MySQL and create a database called db_electronictimesheet. ([For more information abou Mysql click here](https://dev.mysql.com/doc/refman/5.7/en/creating-database.html)).
    <br>3.1 [The database settings are in: src/main/resources/application.properties ](https://github.com/duarterafael/electronic-timesheet-back-end/blob/master/Implementation/electronictimesheet/src/main/resources/application.properties)
4. Run the application.

***
## 2. Documentation
1. With the application running it is possible to access (login: admin / sw: 123) the [swagger](http://localhost:8080/swagger-ui.html#/), which contains information from the project's APIs. 
2. The [folder](https://github.com/duarterafael/electronic-timesheet-back-end/tree/master/Documentation/JavaDoc) contains the project javadoc.
3.  The [folder](https://github.com/duarterafael/electronic-timesheet-back-end/tree/master/Documentation/Postman) contains a [Postman](https://www.getpostman.com) file to test the project APIs.

***
## 3. Database table diagram
1. The [table diagram](https://github.com/duarterafael/electronic-timesheet-back-end/blob/master/Documentation/Database/MER.png) contains two tables. The relationship between these tables is 0:N, so an employee can none or several stored schedules.


