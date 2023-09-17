Welcome to the EcoRacer wiki!

## Game Component Overview

The game UI is a single HTML document made up of these key `<div>` or `<canvas>` sections representing pages, popups, or sections of a screen.
* `id=landscape` is the screen shown when the window is in portrait mode, the game is deigned to work in wide screen or landscape views.
* `id=homepage` is a container for the following
  * `id=startscreen` a brief instruction screen
  * `id=wrapper` where the game is rendered
    * `id=data` shows the various head-up-display information
    * `id=canvasbg` TBD, background of something
    * `id=canvas1` TBD, likely the graphics engine canvas.
    * `id=brake-container` holds the brake control
    * `id=acc-container` holds the accelerate control
    * `id=timer` holds the remaining time widget
    * `id=messagebox` TBD
    * `id=scoreboard` show the list of top scores for the game
    * `id=history` TBD
    * `id=designbutton` holds the button to switch to designing the vehicle
    * `id=resetbutton` holds the button to restart the game
  * `id=design` where the the vehicle design takes place (picking the gear ratio) 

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

The library is used in `design.js` and `submit.js`

### Chipmunk-js (unspecified version)
This is a 2D physics engine used to manage the model for vehicle and road interactions. This library is used to set up the vehicle and road in the physics engine and then render the output through function callback hooks.

The library is used in `extra.js` and `main.js`