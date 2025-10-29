# General Recording information

The information below is relevant for all types of recorders listen on this wiki page.

## Adding nodes to the recording

## Recording data

It is possible to record different types of data independently. 

This as well as saving data to json can be adjusted by enabling or disabling these features in the recorder node:

<img width="256" height="579" alt="Recorder_Data_Types" src="https://github.com/user-attachments/assets/0bd1c591-2b16-45ce-b8f6-3dd78af32db7" />

For more information on json saving, please visit [Replay data in json](https://github.com/Yungsaas/2526-Y3A-Godot-Replay/wiki/Replaying#replay-data-in-json)

### Position recording

The recorder will record relevant 3D or 2D position data, depending on the node type that the recorded node has.

### Input recording

The recorder will record all input events. 

There are exceptions to allow for debugging.

Input actions with the following names will be ignored by the recording:
- "start_recording"
- "stop_recording"
- "start_replay"
- "stop_replay"

### Metadata recording

# Recorder types

There are different types of recorders.

At the moment only one recorder node per scene should be used, otherwise it could lead to unexpected behaviour.

## Recorder (base)
**Node type: Recorder**

## Instant replay recorder
**Node type: Instant Replay Recorder**

## Clip recorder
**Node type: Auto Clip Recorder**

