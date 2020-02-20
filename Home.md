Welcome to the ms3-contacts-web-app wiki!

This web application is developed using **Python Flask.** It is powered by APIs on top of the MySql database on the backend. These APIs are developed using **MuleSoft**.

The basic functionality this web app provides is to manage MS3 employee's contact and address details which are stored in the MySql database. The following are the entities of employees that are stored.
* Employee Identification details
* Address details
* Communication details

The application is pretty simple to use and self-explanatory. Follow the instructions in the readme file in the project repository to run it. The following CRUD operations can be performed from the web applications. 
1. View all employees
2. View each employee address and communication details
3. Create or add an employee with address and communication details
4. Modify or update employee details
5. Delete employee details

The application looks as shown in the image below.

![MS3-Contacts Employees page](https://user-images.githubusercontent.com/13673842/74936291-e1c31300-53b7-11ea-9016-1c43373844d4.png)

In order to run this application successfully, the ms3-contacts Mulesoft application should be running and properly configured in this web application. The data retrieval, create, update and deletion process from the web page happens only through the API exposed from the Mule application. The following are the APIs that are exposed using MuleSoft.
* /employee
* /identification
* /identification/{id}/address
* /identification/{id}/communication

[API Console](https://northcentralus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fpaceuniversity-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!G4MZo_O4NEWy4K3vDc_Vma2Zg58lt9tEmcaGt4vZPoG_bhBYmJNjQ4QQgDM4rQIW%2Fitems%2F01NKJ33BNARITXHNT4WZALRTR5OTISC3R4%3Fversion%3DPublished&encodeFailures=1&ctag=%22c%3A%7B73278AA0-7CB6-40B6-B8CE-3D74D1216E3C%7D%2C2%22&srcWidth=&srcHeight=&width=1920&height=893&action=Access)

![MS3-Contacts API  console](https://user-images.githubusercontent.com/13673842/74891070-e229c280-5353-11ea-8065-c6efe176e18b.png)
