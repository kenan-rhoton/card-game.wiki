To make sure you are using the right technologies in the right way, ask yourself these questions:

- What technologies will help deliver the experience I want to create?
    - Clojure will help us program our rules focusing on the logical behavior
    - Web Technologies will help us present the user with a familiar interface
    - Cards as a very familiar presentation for the game
    - Javascript will help us make the interface more useable and alive
    - Docker will help us have a stable environment and simplify deploying the game
    - Redis will help us save the state of any games so the user can interact with them

- Am I using these technologies in ways that are foundational or decorational?
    - All of the technologies we are using are foundational with the exceptional of Redis (which can be switched for any other persistence implementation) and Docker (which is focused more on the development of the game than the game itself)

- If I'm not using them foundationally, should I be using them at all?
    - Redis can be changed and is designed to be changed if we ever need to
    - Docker is being used to smooth out development and testing

- Is this technology as cool as I think it is?
    - Clojure is, have serious doubts about Javascript (but maybe we just need a better rewrite)

- Is there a "disruptive technology" I should consider instead?
    - I don't understand this question