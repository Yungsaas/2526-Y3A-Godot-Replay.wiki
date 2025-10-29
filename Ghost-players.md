# Ghost player manager
**Node type: Ghost Player Manager**

The purpose of this node is to record and replay the recording for ghost players.

Currently the ghost player manager will only record position and rotation.

## Setup

Setting up the ghost player manager requires several steps:

Add the update function

```gdscript
#call this at the point in time when you want to record data for the ghost player
#we recommend to call it in "func _physics_process(_delta: float) -> void:" of the ghost player manager node
update()
```

Set the player node

```gdscript
#sets the player node for recording
#this also sets the parent etc. to enable creation of ghost players
set_player_node(node)
```

## Advanced setup
```gdscript
#sets the player node for recording
#this should only be used if the player node that has been set is not what changes position and rotation during runtime
set_player_node_raw(node)
```
```gdscript
#sets the ghost player node to something other than the generated one
set_ghost_player_node(node)
```
```gdscript
#deletes the ghost player, in most use cases using stop_ghost_replay should be used instead of this, unsafe
delete_ghost_player()
```

## Recording with ghost player manager

To record, use these functions:

```gdscript
#call when the recording is supposed to start
start_ghost_recording()
```

```gdscript
#call when you want to pause the replay without completely stopping it (for example: player enters pause menu)
pause_ghost_replay()
```

```gdscript
#call when you want to continue a paused replay
continue_ghost_replay()
```

```gdscript
#call when the recording is supposed to stop
stop_ghost_recording()
```

## Replaying with ghost player manager

To generate a ghost player and let it replay the recorded data:

Load the recording

```gdscript
#loads the latest recording in memory
load_from_memory()
```

Start the replay

```gdscript
#generates a ghost player and starts the replay
start_ghost_replay()
```

```gdscript
#stops the ghost replay completely and deletes the generated ghost player
stop_ghost_replay()
```

## Debugging functions

```gdscript
#returns the player node that is being recorded
get_player_node()
```
```gdscript
#returns the ghost player node that will be replaying the recording
get_ghost_player_node()
```