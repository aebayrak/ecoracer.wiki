Welcome to the EcoRacer wiki!

## Project Structure
the code and assets are organized in appropriately named folders

`/images                   <- graphic files`  
`/javascripts/thirdparty   <- code from other sources`  
`/javascripts              <- JS files`  
`/stylesheets              <- CSS files`  
`index.html                <- The homepage with initial DOM elements`  

The project makes use of a few 3rd party libraries.

### jQuery 1.10.2 and jQueryMobile 1.4.3.
When this project was started in the mid 2000s these were essential libraries to get cross browser consistency. These libraries are used to support the traversal and manipulation of the DOM using shorthand syntax, as well as working with event handlers.

This is used throughout the project.

### D3 (3.4.11?)
This is a data visualization library, simplifying the process of taking data and converting to visualization using native HTML capabilities.
D3 is used to plot graphs at the end of the game to show the user a history of their driving strategy's efficiency.

### Chipmunk.js (version?)
TODO