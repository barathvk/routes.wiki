# User Interface
The user interface is a React application using Mobx for state management, Monaco Editor for JSON editing, and Vis.js for network visualization.

The user interface has the following components:
  * Route manager - allows the user to add, modify or remove routes. Also allows the user to modify the request data schema.
  * Schema viewer - shows the current schema
  * Data viewer - displays the data returned from parsing the URL
  * Visualization - displays a network graph of the routes. Highlights a node when a corresponding route is activated
  * Todo App - a sample todo app that utilizes the router to manage a task list. Routes activated while manipulating the task list are highlighted on the visualization component. Data from the task list is saved to local storage. The data entered into the form is validated against the defined in the schema