
## Plugin Settings

* **Meld Studio Websocket IP** - default: 127.0.0.1 - With the ability to set Meld Studio to work across network now, allow for modifying the connection IP Address
* **Allow Pre-Release of Plugin** - default: Off - If this is toggled On, then releases marked as pre-releases, would be considered when determining if there is a new update or not.

---
## Available Actions

### Take Screenshot
Take a screenshot of the current displayed content inside Meld Studio

![Take Screenshot Action](https://github.com/user-attachments/assets/566dc883-2f68-4fe6-b0e4-d9781969fc9e)

### Show Scene
Show the specified scene selected in the dropdown

![Show Scene Action](https://github.com/user-attachments/assets/9c0ddfc0-2750-4226-8ce8-65106fabec83)

#### Properties
* Scene list as created in Meld Studio (displays `Name - Id` since Meld Studio allows the same name on multiple scenes)

### Stage Scene
Stage the scene to be prepared to switch to it

![Stage Scene Action](https://github.com/user-attachments/assets/093a0200-4183-4ce3-bdda-14d2a2d4f727)

#### Properties
* Scene list as created in Meld Studio (displays `Name - Id` since Meld Studio allows the same name on multiple scenes)

### Show Staged Scene
Move the scene that was Staged to be live, and the live scene will move to the staged side.

![Show Staged Scene Action](https://github.com/user-attachments/assets/2ac8cb2e-1503-4f47-a7db-d788840c7750)

### Toggle Record
Turn On/Off Recording in Meld Studio

![Toggle Record Action](https://github.com/user-attachments/assets/ce62bba9-b5fd-4f83-afc8-8882dda660a4)

### Toggle Stream
Turn On/Off Streaming in Meld Studio

![Toggle Stream Action](https://github.com/user-attachments/assets/fbab58b7-3f4a-4361-9a4b-028e21da4b50)

### Effect Visbility

![Effect Visibility](https://github.com/user-attachments/assets/0ec9dc28-4146-4fcf-bd61-ec90843cdbe3)

#### Properties
* Scene list as created in Meld Studio (displays `Name - Id` since Meld Studio allows the same name on multiple scenes)
* Layer list - based on the Scene that was selected
* Toggle/Show/Hide - Action that you want to perform on the Effect
* Effect list - based on Scene and Layer selected that you want to perform the action on

### Layer Visibility

![Layer Visibility](https://github.com/user-attachments/assets/a18446b3-50c6-497a-b156-1e8387d6b721)

#### Properties
* Scene list as created in Meld Studio (displays `Name - Id` since Meld Studio allows the same name on multiple scenes)
* Toggle/Show/Hide - Action that you want to perform on the Effect
* Layer list - based on the Scene that was selected that you want to perform the action on

### Track Monitor

![Track Monitor](https://github.com/user-attachments/assets/452613b3-fedd-4b63-9606-6f7101f42d6b)

#### Properties
* Track List - Audio track list setup in Meld Studio
* Toggle/Cue/Uncue - Action you want to perform on the Track selected

### Track Mute

![Track Mute](https://github.com/user-attachments/assets/6a5d3bce-bb3d-4500-b80c-0145901f3c29)

#### Properties
* Toggle/Mute/Unmute - Action you want to perform on the selected Track
* Track List - Audio track list setup in Meld Studio


