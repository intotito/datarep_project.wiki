## Welcome to the datarep_project wiki!

This wiki page describes the assessment rubrics for this project and explains how the application was designed to capture al the requirements as stated on the Project brief. the list shown below is a summary of the minium requirements for the project.
- The Application must run and be developed using the MERN technology stack
- The Application should make use:
  - Client Side routing
  - At least four (4) components
  - The Server to write data to the database
  - The Server to update and delete data.
  - The Application both Client and Server must be structed in stadard, organised and consistent fashion. 
  - There must be comment for each non-obvious line of code.
 
### Components
#### Header
This component displays the header as shown in every page of the Web Application. The Header component is rendered in a dynamic way that when the user is logged into the Application the name of the user is displayed on the far right corner of the Header with the Sign out option visible for the user to sign out. 
When there is no user currently logged in the Header only displays the Application title on the Left hand side of the Header. On instantiation of the Component, the currently logged in user represented as a JavaScript object is passed in as a properties which will be used to populate the relevant values in the Component (if there is a logged in user).

![image](https://user-images.githubusercontent.com/85821666/211306249-d570129e-7ac7-450a-894f-d24993dcaf29.png)
Fig: Header when a user is signed in 

![image](https://user-images.githubusercontent.com/85821666/211312886-b9268961-37c2-4945-ae76-0097c6ea54a5.png)
Fig: Header when no user is signed in

##### Footer
This component displays the footer as shown in every page of the Web Application. This container is static and does nothing but display the footer of the Web Application. 
![image](https://user-images.githubusercontent.com/85821666/211306522-38bedc02-bc83-4d21-961e-0b12b2280936.png)

### DashBoard
This component displays a saved user information, these include the personal information and a list of the user's public repositories. Information displayed on this page is dependent on the currently selected user on the SideNav Component. This component maintains state which will cause the component to be re-rendered when the state changes. The component also make use of the Effect hook to load the repository whenever any lifecycle event of the component takes place, the effect is controlled by the value of the currentUser, so the effect will be run not only when the component is mounted but also when the value of the currentUser changes. 

![image](https://user-images.githubusercontent.com/85821666/211308924-1024e3c6-553e-4e0a-b36c-e51ecb8072d4.png)

#### SideNav 
This component displays the side navigation bar of the Web Application. It forms the basis for navigating through the Application. On the component, the currently logged in user is displayed as the topmost user while a list containing all saved users id displayed under it. Each User displayed on the sidenav will be equally displayed on teh DashBoard when clicked.  This component makes use of the side effect hook to load information from the database when it is mounted. When this component mounts a http request is made to the server to get currently logged in user and the list of saved users, if the former fails to find a user, then the user will be redirected to the login page. The component also maintains a state in the form of the currently logged in user, meaning that whenever the user logs out, it will force a re-render which will inturn result in getting back no value for the user thereby redirecting the user back to the login page. 

![image](https://user-images.githubusercontent.com/85821666/211310394-a325a1cc-6e03-40ad-9085-ea84dc2af32f.png)

#### AddUser
This component provides the means of saving a new user in the Web Application. When information about the user is entered more information about the user is fetched using the Github API before finally writing to the underlying MongoDB Database via the Server.

![image](https://user-images.githubusercontent.com/85821666/211311608-e0b8c1a2-b8f6-46ea-b085-54cef3ac6b4c.png)


#### EditUser
This component is used to edit information about a saved user, this usually is the display name and avatar of the user.

![image](https://user-images.githubusercontent.com/85821666/211312004-5e164681-cc99-4621-addc-1936f1136af3.png)


#### SignIn
This component provides the user with the means to sign in and use the Web Application. The Application expects one user using the application at a given time and thus have a collection with only one entry (document) which represents the currently logged in user. When a user signs out the entry is deleted from the database. 
When a user attempts to sign in the id provided will be crossed checked for validity using the Github API before the user can be let into the application. 

![image](https://user-images.githubusercontent.com/85821666/211313029-bc43a651-59be-4af5-a961-49779175b98d.png)
