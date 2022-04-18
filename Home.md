# vrdavis-frontend

## Main pages:
### App.tsx
Contains the **VRCanvas** element which creates the three-dimensional virtual environment.
The VRCanvas element contains a **Plane** element in order to represent the floor and to make the environment appear less spars and vertigo inducing.
The VR controllers are added to the virtual environment using the **DefaultXRControllers** element.
The component **HandMenu** attaches a floating menu to the player's left controller.
Next there is the **WorldspaceMenu** which a standalone menu present in the virtual environment which the player can interact with and the **DataObject** is the element which will visualise and control the interaction with the data cube streamed from the server.

## Components:
### Button.js
A button component for the VRCanvas GUI and is used to trigger function on the select interaction.
It is used within Panel components to construct the user interface.