## Web application
### MERN Stack
adAstra is a web application built using the MERN Stack (MongoDB, Express, React, Node). built with the MERN stack (MongoDB, Express, React, and Node). adAstra's core application encompasses a backend built on MongoDB and Express to minimize user authentication and browsing data. The frontend features frontend agnostic APIs servicing the web in conjunction with client side that render with React and React Native with Redux.

Here is the place for more detail about the MERN implementation and the visualization.

### Backend
The MongoDB has the following schemas: user, post, comment, cosmicobject, event, weather. Below is our post Schema. A post represents a user's footprint tracked in the user's history. The posts are stored as a tree, with a parent and child relationship through any follow-up comments on the post.

![Screen Shot 2019-11-25 at 7 44 44 AM](https://user-images.githubusercontent.com/35883332/69560874-4c071b80-0f61-11ea-9a40-4518cf95c215.png)

### Frontend
Below is a representation of our root directory illustrating the paths that were used for this project. Paths were appropriately restricted based on the user login status.


![Screen Shot 2019-11-25 at 9 00 22 AM](https://user-images.githubusercontent.com/35883332/69561356-19115780-0f62-11ea-93c4-f6896667dd5e.png)


## API Integration

These are the following APIs we investigated and integrated throughout our backend and frontend.
* NASA APIs
* Weather APIs
* Calendar APIs
* Map APIs