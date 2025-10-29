# Replay controller 
**Only works with addon**

A timeline sider in the in-game UI lets users move to any point in the recording.

By adjusting the slider the recorded nodes get set to their exact position and state in this frame.

A UI button is used to Play/Stop the replay.

https://github.com/user-attachments/assets/7fb681cc-5214-4bdd-9228-755ebf145245

The game nodes can be resumed from any frame of the recording by clicking on the screen.

# Replay data in memory

The replay data in memory is saved in unordered multimaps, which map recorded data to each recorded frame.

That data is not editable but can be overwritten by either making a new recording or loading a recording from json.

# Replay data in json

Under the replay_qol folder there will be a folder called "json", it will contain all of the recorded data.

<img width="212" height="173" alt="Screenshot 2025-10-29 154304" src="https://github.com/user-attachments/assets/c5173822-e242-4551-b8d6-947b4b802af5" />


The recorder node contains a slot for each type of json data.

<img width="407" height="121" alt="Screenshot 2025-10-29 153010" src="https://github.com/user-attachments/assets/0b2ef2d6-1872-4aac-86b0-6624132438df" />

Simply drag and drop the json files into the corresponding slot and thedata will be loaded upon game launch

# Input visualizer

When entering the replay menu, there will be a container, showing a queue of the most recent inputs.

*This works with the replay only if input recording was enabled before recording*

<img width="121" height="321" alt="Screenshot 2025-10-29 152543" src="https://github.com/user-attachments/assets/98a3db3c-23d9-482f-9c56-2b3334efd778" />
