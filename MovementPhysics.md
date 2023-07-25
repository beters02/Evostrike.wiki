# Documentation for the Provided Code

## Module: MovementController

This module contains functions related to controlling the movement of a player character in a game. It applies friction, acceleration, and velocity modifications based on the player's input and the game's physics rules.

### Required Module
- `GroundCast`: A module that provides information about the ground below the player character. This module is required for proper functionality and should be properly implemented in the game.

### Module Functions

#### `ApplyGroundVelocity()`
```lua
function module:ApplyGroundVelocity()
```
- **Description**: Applies ground velocity to the player, considering the player's input and acceleration direction.
- **Parameters**: None
- **Return**: None

#### `ApplyGroundAcceleration(wishDir, wishSpeed)`
```lua
function module:ApplyGroundAcceleration(wishDir, wishSpeed)
```
- **Description**: Applies ground acceleration to the player based on the desired direction and speed.
- **Parameters**:
  - `wishDir` (Vector3): The desired direction of acceleration.
  - `wishSpeed` (number): The desired speed to achieve with the acceleration.
- **Return**: None

#### `ApplyAirVelocity()`
```lua
function module:ApplyAirVelocity()
```
- **Description**: Applies air velocity to the player when they are in the air (not grounded), taking into account the player's input and air speed.
- **Parameters**: None
- **Return**: None

#### `ApplyAirAcceleration(wishDir, wishSpeed)`
```lua
function module:ApplyAirAcceleration(wishDir, wishSpeed)
```
- **Description**: Applies air acceleration to the player based on the desired direction and speed when they are in the air (not grounded).
- **Parameters**:
  - `wishDir` (Vector3): The desired direction of acceleration.
  - `wishSpeed` (number): The desired speed to achieve with the acceleration.
- **Return**: None

#### `GetAccelerationDirection()`
```lua
function module:GetAccelerationDirection()
```
- **Description**: Calculates the direction of acceleration based on the player's input.
- **Parameters**: None
- **Return**:
  - `Vector3`: The acceleration direction based on the player's input. If there is no input (both forward and side are 0), it returns `Vector3.zero`.

#### `GetMovementVelocityForce()`
```lua
function module:GetMovementVelocityForce()
```
- **Description**: Returns a Vector3 representing the movement velocity force used for ground movement.
- **Parameters**: None
- **Return**:
  - `Vector3`: The movement velocity force.

#### `GetMovementVelocityAirForce()`
```lua
function module:GetMovementVelocityAirForce()
```
- **Description**: Returns a Vector3 representing the movement velocity force used for air movement.
- **Parameters**: None
- **Return**:
  - `Vector3`: The air movement velocity force based on the player's input.

#### `ApplyFriction(modifier)`
```lua
function module:ApplyFriction(modifier)
```
- **Description**: Applies friction to the player's velocity, slowing them down over time.
- **Parameters**:
  - `modifier` (optional, default: 1): A number representing the friction modifier to apply. Higher values will result in more significant friction effects.
- **Return**: None

### Module Usage

1. First, ensure the `GroundCast` module is properly implemented and required in the game. It is essential for ground-related calculations.

2. Use the `ApplyGroundVelocity()` function to apply ground velocity to the player. This function calculates the desired movement direction and speed based on the player's input.

3. The `ApplyGroundAcceleration(wishDir, wishSpeed)` function applies ground acceleration to the player, using the desired direction and speed as input.

4. The `ApplyFriction(modifier)` function slows down the player's velocity over time by applying friction. You can customize the friction effect using the optional `modifier` parameter.

5. When the player is in the air (not grounded), use the `ApplyAirVelocity()` function to apply air velocity based on the player's input.

6. The `ApplyAirAcceleration(wishDir, wishSpeed)` function applies air acceleration to the player when they are in the air.

7. The `GetAccelerationDirection()` function calculates the direction of acceleration based on the player's input.

8. The `GetMovementVelocityForce()` and `GetMovementVelocityAirForce()` functions return the movement velocity forces used for ground and air movement, respectively.

Note: Ensure that the module is properly set up and called within the game's player character controller to achieve the desired movement behavior. Proper implementation of `GroundCast` and other necessary components is crucial for accurate movement control.