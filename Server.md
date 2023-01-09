## Server
The server side technology used for the Web Application which is based on MERN is the Express JS JavaScript Framework. 
#### Middleware
The built in middle ware for parsing response body was used. 

`app.use(express.urlencoded({`
    `extended: true`
`}));`

`app.use(express.json());`

The server creates and maintains connection with the Database Server (Mongo DB) using the Mongoose Framework for accessing MongoDB Clusters. 

As part of the specification for the Web Application, the Server receives and processes requests for `get, post, put & push` html requests. This inturn generates corresponding reqeusts the Mongo DB database for relevant data to send back to the client making the request. 
#### GET
The get which is used to CR(ead)UD entries from the database request is serviced on the following paths
 - `api/friends` : This fetches the list of saved users from the Database. The response object contains the number of entries fetched. 
 - `api/user`: This fetches the currentlly signed in user if any, the response object contains the number of entries fetched. 
#### POST
 The post which is used to C(reate)RUD entries on the database, request is serviced on the following paths
 - `api/adduser`: This is where information about the user of the application's data is received and saved to the database. 
 - `api/addfriend` : This is where information about a user to be added is receive and subsequently saved to the database. 
#### PUT
The put which is used to CRU(pdate)D entries in the database, request is serviced on the following paths
 - `api/editUser/:id`: This is where updated information about the user is received and subsequently forwarded to the database for modification. 
#### DELETE 
The delete which is used to CRUD(elete) entries in the database, request is serviced on the following paths
 - `api/signout`: This is where information that the user is to be deleted is received and forwarded to the database for action. 
 - `api/deleteFriend`: This is where information about a user to be deleted is received and forwarded to the database for action. 