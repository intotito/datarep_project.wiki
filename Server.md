### Server
The server side technology used for the Web Application which is based on MERN is the Express JS JavaScript Framework. 
#### Middleware
The built in middle ware for parsing response body was used. 

`app.use(express.urlencoded({`
    `extended: true`
`}));`

`app.use(express.json());`

The server creates and maintains connection with the Database Server (Mongo DB) using the Mongoose Framework for accessing MongoDB Clusters. 

As part of the specification for the Web Application, the Server receives and processes requests for `get, post, put & push` html requests.