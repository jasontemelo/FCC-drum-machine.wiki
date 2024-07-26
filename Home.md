Welcome to the FCC-drum-machine wiki!

Here is the live version of the app: https://fcc-drum-machine-jason-temelo.netlify.app/

# Intro
I created this project as part of FreeCodeCamp's Front-End Development Libraries certification. 


# How it Works
* Play nine different drum set sounds using your keyboard or computer mouse.
* I assigned the following sounds to each key:
* * Q: heater 1
* * W: Heater 2
* * E: Heater 3
* * A: Heater 4
* * S: Clap
* * D: Open High Hat
* * Z: Kick and Hat
* * X: Kick
* * C: Closed High Hat

# Technologies Used
* HTML
* CSS
* React.js
* Visual Studio Code

# How I made it:
I used Visual Studio Code with Node.js to create a boilerplate React v18 app.,FreeCodeCamp provided seven user stories that I must include in this project to pass the test.

* User Story #1: I should be able to see an outer container with a corresponding id="drum-machine" that contains all other elements.

* User Story #2: Within #drum-machine I can see an element with a corresponding id="display".

* User Story #3: Within #drum-machine I can see 9 clickable drum pad elements, each with a class name of drum-pad, a unique id that describes the audio clip the drum pad will be set up to trigger, and an inner text that corresponds to one of the following keys on the keyboard: Q, W, E, A, S, D, Z, X, C. The drum pads MUST be in this order.

* User Story #4: Within each .drum-pad, there should be an HTML5 audio element which has a src attribute pointing to an audio clip, a class name of clip, and an id corresponding to the inner text of its parent .drum-pad (e.g. id="Q", id="W", id="E" etc.).

* User Story #5: When I click on a .drum-pad element, the audio clip contained in its child audio element should be triggered.

* User Story #6: When I press the trigger key associated with each .drum-pad, the audio clip contained in its child audio element should be triggered (e.g. pressing the Q key should trigger the drum pad which contains the string Q, pressing the W key should trigger the drum pad which contains the string W, etc.).

* User Story #7: When a .drum-pad is triggered, a string describing the associated audio clip is displayed as the inner text of the #display element (each string must be unique).


