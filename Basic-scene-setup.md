# Interactable object setup

* Add an InteractArea3D as a child of your object.
* Add a CollisionShape3D (and a Marker3D, optionally) as a child of the InteractArea3D
* Add a script to your root object
<img width="293" height="111" alt="image" src="https://github.com/user-attachments/assets/2fc50e87-74a4-44d7-bded-af8a8980d9a3"/>

* Setup interactions on the InteractArea3D's Inspectort tab
* Connect the signals on the InteractArea3D's Signals tab (action_start is usually chosen for press interactions, while action_finish is for hold interactions)
* If you have a single action, just add the code you want to run on `_on_interact_area_action_start()`
* For multiple actions, it's often best to use `match` cases with the action's label, as per the example below:
<img width="940" height="539" alt="image" src="https://github.com/user-attachments/assets/1679088b-d7a8-45d4-9f05-04ba99680271" />

# Interaction Hints setup
simply add the InteractionHints3D node as a child of the scene's root. further setup is described on [[InteractionHints3D]]