Inherits Area3D.
Main component of the system, holds and manages interactions.

# Adding Actions
To add actions, select the InteractArea3D on your scene tree and look at the inspector\
<img width="551" height="390" alt="image" src="https://github.com/user-attachments/assets/a7d1e255-e83d-40e8-a09d-5dc1c0f7110c" />

The Interactions array will hold all InteractAction objects, just add an item, asign a new InteractAction to it and change its properties.

# Changing the hint placement
Over on the inspector, drag into the Hint Marker slot any node that inherits Node3D (or Node2D). Markers are ideal for being easily visible on the editor, and not in-game.

<img width="545" height="100" alt="image" src="https://github.com/user-attachments/assets/15fd3f4b-5876-4ff3-a437-362fa53d1739" />


# Methods

### `disable_action(action_hint: String)`
Greys out the chosen action, making it unselectable.

### `enable_action(action_hint: String)`
Enables disabled action.

### `hide_action(action_hint: String)`
Hides action from InteractHint3D. Hidden actions will automatically be disabled.

### `show_action(action_hint: String)`
Shows action on InteractHint3D. Shown actions will automatically be enabled.

### `send_start(action: InteractAction)`
Signals that an action has started

### `send_cancel(action: InteractAction)`
Signals that an action has been cancelled

### `send_finish(action: InteractAction)`
Signals that an action has finished successfully
