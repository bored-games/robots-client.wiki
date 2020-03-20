## Types
Name | Values
---- | ------
`Color` | Red, Green, Blue, Yellow, Silver
`Goal` | RedMoon, GreenMoon, BlueMoon, YellowMoon, RedPlanet, GreenPlanet, BluePlanet, YellowPlanet, RedCross, GreenCross, BlueCross, YellowCross, RedGear, GreenGear, BlueGear, YellowGear
`Direction` | Left, Up, Down, Right


## Type aliases

#### Simple type aliases

Name | Type | Description
---- | ---- | -----------
`Grid` | `Array (Array Int)` | A 16 by 16 array of spaces for visualizing the game board. Using `Array` as opposed to `List` is useful for indexing.
`Coordinate` | `(Int, Int)` | An *x*, *y* coordinate pair.

#### Goal
Name | Type | Description
---- | ---- | -----------
*pos* | `Coordinate` | Location of the goal.
*symbol* | `GoalSymbol` | The symbol to visualize.
*active* | `Bool` | Whether the goal is currently "active".


#### Move
Name | Type | Description
---- | ---- | -----------
*color* | `Color` | The color of the moving robot.
*direction* | `Direction` | The direction to move the robot.

#### Chatline
Name | Type | Description
---- | ---- | -----------
*user* | `User`| User (or system) sending the message.
*msg* | `String` | The message.
*kind* | `Int` | A code used for differentiating system messages, user messages, etc.

#### Robot
Name | Type | Description
---- | ---- | -----------
*pos* | `Coordinate` | Current location of the robot.
*color* | `Color` | The color of the robot.
*moves* | `List Direction` | A list of directions for which the robot is unblocked.


#### User
Name | Type | Description
---- | ---- | -----------
*username* | `String` | User's username.
*color* | `String` | Username color.
*score* | `Int` | A running tally of points.
*is_admin* | `Bool` | Whether the user is a room's admin.
*is_muted* | `Bool` | Whether the user may make polls and chat.