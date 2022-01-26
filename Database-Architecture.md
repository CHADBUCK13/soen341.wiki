# Database Architecture

This is based on Firestore, NoSQL database architecture in which data is stored as documents in JSON format. Each document is held within a collection. Collections hold documents, documents can have subcollections and subcollections have documents and so on. There are 5 top level collections (meaning they are not a subcollection of any document). These are logical groupings and have not been maximized to reduce cost on necessary queries. Although the overall architecture should change, there is a good chance that fields are added or removed based on decisions made during development. Therefore, all queries should be coded defensively to ensure there are no bugs when it comes to these lack of data fidelity. 

More information on Firestore NoSQL structure can be found [here](https://firebase.google.com/docs/firestore/data-model)

![](https://github.com/CHADBUCK13/soen341/blob/main/resources/Screenshot%202022-01-26%20171822.png)