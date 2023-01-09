### App. Structure
The Web Application was structured using best practices wherever possible. Each component is contained on a separate file for easing modification. The functional component model was chosen over the class components. This was chosen to avoid the uncertainty involved in using `this` in a react component and to avoid boiler plate codes that involves binding to `this`. 
The Client and Server side of the application source codes where separated into distinct folder hierarchy.

### Promise
Methods implemented on the Server side of the Web Application were done using the a Promise based callback to various requests to the database. This enable all the operation on the Server side of the application to be done in a clean and consistent manner considering that Promise based callback is increasingly becoming the standard as opposed to function callbacks. 

### AJAX
AJAX technology were utilized extensively to extract information from the server, this was mostly done using the `axios` library. 

### Bootstrap
Bootstrap for react was used extensively for rendering the html component for a better user experience