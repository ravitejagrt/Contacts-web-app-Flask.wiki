Welcome to the ms3-contacts-web-app wiki!

This web application is developed using **Python Flask.** It is powered by APIs on top of the MySql database on the backend. These APIs are developed using **MuleSoft**.

The basic functionality this web app provides is to manage MS3 employee's contact and address details which are stored in the MySql database. The following are the entities of employees that are stored.
* Employee Identification details
* Address details
* Communication details

The following are the APIs that are exposed using MuleSoft.
* /employee
* /identification
* /identification/{id}/address
* /identification/{id}/communication

