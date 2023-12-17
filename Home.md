Welcome to the EcoRacer wiki!

The project source code is documented with JSDoc style comments, providing low level details and type hints for IDEs. This wiki covers the project at a high level and is divided into broad subject-oriented sections.

# User Interface Workflow

The game UI consists of a number of screens, this diagram shows how the user can navigate between them.

```mermaid
---
title: UI Screen Transitions
---
stateDiagram-v2
direction LR
state if_state <<choice>>
[*] --> if_state
if_state --> Landscape : Device is Landscape
if_state --> Portrait : Device is Portrait
Portrait --> Landscape : Device Rotated
Landscape --> Portrait : Device Rotated

state Portrait {
   Rotate : Rotate Message
   [*] --> Rotate
}

state Landscape {
   Login : Login Page
   GamePlay : Game Play
   GameOver : Game Over
   [*] --> Login
   Login --> Instructions
   Instructions --> GamePlay
   GamePlay --> Design
   Design --> GamePlay
   GamePlay --> GameOver
   GameOver --> GamePlay
   GameOver --> History
   History --> GameOver
}
```

The UI screens and navigation between them is implemented with a very simple set of rules. All screens are defined in the `index.html` file as `div` elements within the `body` element. A JavaScript function `ChangePage()` takes care of making the desired `div` visible while hiding the others.

To maintain a consistent look, feel, and element placement and sizing, a standard set of regions, or panels, are defined as CSS classes. The layout of these panels and their names are depicted below.

| Left Panel | Top Panel | Right Panel |
| --- | --- | --- |
| Left Panel | Center Panel | Right Panel |
| Left Panel | Bottom Panel | Right Panel |

# Working with the code
## Code Organization
the code and assets are organized in appropriately named folders

`/images                   <- graphic files`  
`/javascripts/thirdparty   <- code from other sources`  
`/javascripts/server       <- predefined JSON replies for test/development`  
`/javascripts              <- JS files`  
`/stylesheets              <- CSS files`  
`index.html                <- The homepage with initial DOM elements`  

## JS Files

* `design.js` this module provides the rendering code and event handling for the design page.
* `drivetrain-model.js` this module contains constants and functions that model the vehicle drivetrain and battery.
* `game-landscape.js` this module handles the rendering of the bottom panel of the game play page, where the track elevation and player positions are shown.
* `game-physics.js` this module manages the physics engine, handles time events, rendering of the center panel of the game play page, and determines game ending conditions.
* `ghost-control.js` this module loads AI control data from the server and applies actions to the AI player based on their current position.
* `globals.js` this module is a placeholder for data used across multiple modules but doesn't have a strong relationship with any of them.
* `main.js` this module is the game entry point, it contains event handlers for the login screen, intro page, gameplay acceleration/braking, and navigation buttons. It is the glue that brings all the other modules together.
* `player.js` this module defines a generic player and exports an instantiated list of players for other modules to use.
* `server.js` this module contains the various requests made to the game server for persistent data.
* `stats.js` this module is not currently in use; it's believed to be legacy code from prior iterations of the game.

## External Dependencies (3rd party code) 

The project makes use of a few 3rd party libraries.

### jQuery version 3.7.1
[jQuery](https://api.jquery.com/) is used throughout the project for a handful of functions, the key ones in use are:
* `$().show()` and `$().hide()` to show and hide elements.
* `$().removeClass()` and `$().addClass()` to manipulate the class list of an element for CSS effects.
* `$().html()` to update the inner HTML values of elements.
* `$().on()` to attach and handle events on elements.
* `$.get()` and `$.post()` to handle server communications.

### D3 version 3.4.11

[D3.js](https://d3js.org/what-is-d3) is a data visualization library, simplifying the process of taking data and converting to visualization using native HTML capabilities. D3 is used to plot graphs at the end of the game to show the user a history of their driving strategy's efficiency.

The library is used in `design.js` to render the rotating gears and in `server.js` to render the history plot of user actions during game play.

### Chipmunk-js (unspecified version)
[Chipmunk-js](https://github.com/josephg/Chipmunk-js) is a 2D physics/game engine used to manage the model for vehicle and road interactions. Its full API can be decuded from [here](https://chipmunk-physics.net/release/Chipmunk-6.x/Chipmunk-6.1.1-Docs/) and [here](https://chipmunk-physics.net/release/Chipmunk-6.x/Chipmunk-6.1.1-API-Reference/). This library is used to set up the vehicles, sensors, and road in the physics engine and then render the output through function callback hooks. The library is used primarily these files:

* `game-physics.js` where road and sensor objects are added, and game engine time is advanced
* `player.js` where vehicle components are added to the game engine

## Process & Tools
> [!NOTE]
> 3rd party code is excluded from the processes and tools recommendations as they are maintained by other developers. Any tool specific configuration files in this repository should be configured to exclude the 3rd party folder.

### ES6 Modules
All source files are written as ES6 modules. ES6 modules run under the browsers in strict mode which allows the detection of a myriad of bugs relating to unintended reuse of global variables, the auto-creation of variables, and allowing newer variable types 'let' and 'const' that help capture usage intent a bit better.

### JSDoc
The project uses [JSDoc](https://jsdoc.app/) style comments to document the code. JSDoc is supported by many IDEs and allows them to provide an extra layer of protection against bugs when type hints are included in the comments. JSDoc brings some of the benefits of TypeScript without having to re-write the entire legacy code base and complicate the build/deployment process with TypeScript transpilers.

### Prettier
[Prettier](https://prettier.io/) is the opinionated code formatter. It is universally recommended to stick to a coding standard for a given project so that all the code looks the same and is written with the same style rules. This project includes `.prettierrc` and `.prettierignore` files to support developers with this cause. In order to use those files, additional IDE setup is needed, as is the need to install `NodeJS` and `npm`.

### ESLint
[ESLint](https://eslint.org/) or ECMA Script Lint is a JavaScript tool that scans the code looking for real and potential problems. A project-wide ESLint configuration file has not been included yet, as rules for the project have not been established. ESLint has been used by individual developers on their local machines and is recommended for working on a project of this size. It is hoped that ESLint is adopted by the project in the near future.

