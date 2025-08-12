This is a simple input mechanism I made for my Gamemaker Studio 2 projects.

First, an enum of all possible inputs are created.

Then the game's inputs are defined in 2 3D arrays: gInpsKBPlayer (keyboard) and gInpsKBPlayer (gamepad) for each player

Which are defined like: global.gInpsKBPlayer[0][Inputs.Shoot] = [vk_ctrl, vk_space]

First index is the player id, second index is the input type and they each hold a list of possible inputs.

"player id" is used for giving each player a different setup,
"input type" is an enum that holds the types of input for the game such as Inputs.Shoot
"input keys/buttons" is an array that holds all possible inputs for that action

The functions check for the input type for the specified player, check for all the given inputs and returns the result.

It can be used to get both analog or boolean inputs.

Providing the functions a player id checks for inputs of that player, while providing it the player id of "-1" checks for all players.

This allows for adding new inputs easily and also being able to modify them easily.
