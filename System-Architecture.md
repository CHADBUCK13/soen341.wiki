The system will be composed of 3 main parts. First the 'frontend' which is composed of the UI and UI logic for the web app. This is the portion of the app that a user will interact with. The second is the web API. This will provide a level of abstraction between the web app and the Firestore database. All the functions/logic for storing, updating and deleting data in the database will be provided through this API. All data will be stored on a Firestore database which is a NoSQL database. The database architecture can be found [here](https://github.com/CHADBUCK13/soen341/wiki/Database-Architecture).

![](https://github.com/CHADBUCK13/soen341/blob/main/resources/Screenshot%202022-01-24%20100036.png)

_This figure shows a horizontal view of the system architecture._


![](https://github.com/CHADBUCK13/soen341/blob/main/resources/Screenshot%202022-01-24%20100057.png)

_This figure shows how the data is abstracted through each layer._


![](https://github.com/CHADBUCK13/soen341/blob/main/resources/Screenshot%202022-03-11%20140340.png)

_This figure shows how data is manipulated by and displayed to the user._ 

![](https://github.com/CHADBUCK13/soen341/blob/main/resources/Screenshot%202022-03-16%20165414.png)

_This figure shows the breakdown of the above MVC architecture model._ 
