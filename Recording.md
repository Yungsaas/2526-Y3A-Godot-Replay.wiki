**General Recording information**

*The information below is relevant for all types of recorders listed on this wiki page.*

# Adding nodes to the recording

There four different ways to add nodes to the recorder.
*Note that nodes that have not been added to a recorder will not get recorded!*

## Adding nodes through the "recording" group

If you are using the addon, a group called "recording" will be created automatically.

In case that you are only using the extension without the addon, you will have to create a group called "recording" manually to use this method.

To add nodes to the recorder, you need to add them to the recording group:

<img width="820" height="317" alt="AddToGroup_final" src="https://github.com/user-attachments/assets/68dc9ea8-9e56-4b0e-822c-9ae397520b15" />

## Adding nodes using the Nodes Array in the Recorder node properties

To add nodes this way you simply have to drag and drop them into the Nodes Array:

https://github.com/user-attachments/assets/3573bf0e-e254-43b4-97e9-ae92a9ba7fc1

*video example of how to use this feature*

## Adding nodes in gdscript code

```gdscript
recorder.add_node($"../ExampleNode")
```

This code will add the node ExampleNode to the recording.

## Adding node groups in gdscript code

```gdscript
recorder.add_recording_group("ExampleGroup")
```

This code will add all nodes in the group ExampleGroup to the recording.


# Recording data

It is possible to record different types of data independently. 

This as well as saving data to json can be adjusted by enabling or disabling these features in the recorder node:

<img width="256" height="579" alt="Recorder_Data_Types" src="https://github.com/user-attachments/assets/0bd1c591-2b16-45ce-b8f6-3dd78af32db7" />

For more information on json saving, please visit [Replay data in json](https://github.com/Yungsaas/2526-Y3A-Godot-Replay/wiki/Replaying#replay-data-in-json)

## Position recording

The recorder will record relevant 3D or 2D position data, depending on the node type that the recorded node has.

## Input recording

The recorder will record all input events. 

There are exceptions to allow for debugging.

Input actions with the following names will be ignored by the recording:
- "start_recording"
- "stop_recording"
- "start_replay"
- "stop_replay"

## Metadata recording

To add metadata to the recording you have to define in gdscript code, which node and which metadata from that node you want to record.

```gdscript
recorder.add_custom_data($"../ExampleNode","ExampleMetadata")
```
This example code snippet will record the metadata "ExampleMetadata" from the node "ExampleNode".

# Recorder types

There are different types of recorders.

At the moment only one recorder node per scene should be used, otherwise it could lead to unexpected behaviour.

## Recorder (base)
**Node type: Recorder**

This is the base recorder, which the other recorder types are inheriting from.

It is supposed to be used for all base recording purposes.

List of gdscript functions and their purpose:

```gdscript
#call this when you want the recorder to record the data
#we recommend to call it in "func _physics_process(_delta: float) -> void:" of the Recorder node
update()
```

### Node related
```gdscript
#adds node to the recording
add_node(node)
```
```gdscript
#removes node from the recording (use before deleting nodes from the scene if they are being recorded)
remove_node(node)
```
```gdscript
#sets the tracked nodes to the passed node array
set_tracked_nodes(new_tracked_nodes_array)
```
```gdscript
#adds all nodes of a group to the recording
add_recording_group(group_name)
```
```gdscript
#adds metadata of a node to the recording, required when wanting to record metadata
add_custom_data(node,metadata_name)
```

### Functionality
```gdscript
#starts the recording
start_recording()
```
```gdscript
#stops the recording
stop_recording()
```
```gdscript
#starts the replay
start_replay()
```
```gdscript
#stops the replay
stop_replay()
```

### Data related
```gdscript
#sets the path to which the recording json for 2d position recordings should be saved
set_2d_json_path(json_path)
```
```gdscript
#sets the path to which the recording json for 3d position recordings should be saved
set_3d_json_path(json_path)
```
```gdscript
#sets the path to which the recording json for input recordings should be saved
set_input_json_path(json_path)
```
```gdscript
#sets the path to which the recording json for metadata recordings should be saved
set_custom_json_path(json_path)
```
```gdscript
#loads the recording from the set json file paths into memory for replaying
load_json_file()
```

### Misc and debugging
```gdscript
#returns a bool of whether the recording is currently being replayed or not
get_replay_state()
```
```gdscript
#prints all actions that are being pressed 
check_input()
```
```gdscript
#prints all tracked nodes
debug_print_array()
```
```gdscript
#prints all positions from all nodes that have ever been recorded, very heavy
debug_print_positions()
```


## Instant replay recorder
**Node type: Instant Replay Recorder**

The instant replay recorder records the last set amount of frames upon pressing the replay hotkey.

The amount of recording frames can be modified in the instant replay recorder properties

<img width="413" height="52" alt="image" src="https://github.com/user-attachments/assets/332cbcf8-8e31-44ff-bdcc-cf99ffc6fbbb" />

## Clip recorder
**Node type: Auto Clipping Recorder**

The clip recorder will save clips as json files.

The clip size depends on the recording length + clip buffer size * 2(front buffer and end buffer).

The clip buffer size defines the amount of frames that are saved before the clip recording started and after the clip has ended.

The buffer size can be defined in the node properties of the clip recorder

<img width="259" height="132" alt="image" src="https://github.com/user-attachments/assets/a1d2b8ea-97b1-42fd-8903-d8b57fc7dd61" />

There are two functions that can be called to start and end the clip:
```gdscript
#starts recording the clip
#example: call it when a player gets a kill to start the clip
clip_begin()
```
```gdscript
#ends the clip recording
#example: call it when player got a second kill and x amount of time has passed to save a double kill clip
clip_end()
```

There is also a plan to add a function to abort the clip (for example the timer for a double kill has run out, so the clip gets discarded)

This function is still work in progress and is currently not callable
```gdscript
clip_abort()
```
