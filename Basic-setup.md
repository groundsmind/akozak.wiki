# Project setup
* (pending approval on the asset store but just enable the plugin on `Project -> Project Settings -> Plugins`)
<img alt="image" src="https://github.com/user-attachments/assets/61028e14-070d-49bb-93ad-e29b38bdaa47" />


# Interactable object setup

* Add an InteractArea as a child of your object's Area.
* Add a CollisionShape (and a Marker, optionally) as a child of the Area
* Add a script to your root object
<img width="214" height="126" alt="image" src="https://github.com/user-attachments/assets/56ac5b30-474e-4876-afbd-0d064c4e402b" />

* Setup interactions on the InteractArea's Inspectort tab
* Connect the signals on the InteractArea's Signals tab (action_start is usually chosen for press interactions, while action_finish is for hold interactions)
* If you have a single action, just add the code you want to run on `_on_interact_area_action_start()`
* For multiple actions, it's often best to use `match` cases with the action's label, as per the example below:
<img alt="image" src="https://github.com/user-attachments/assets/1679088b-d7a8-45d4-9f05-04ba99680271" />

# Interaction Hints setup
* simply add the InteractionHints(3D/2D) node as a child of the scene's root. further configuration is described on [[InteractionHints]]
<img alt="image" src="https://github.com/user-attachments/assets/dea8b3cf-8816-4eef-a714-1692b19fb7c5" />
