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

## Instant replay recorder
**Node type: Instant Replay Recorder**

## Clip recorder
**Node type: Auto Clip Recorder**

