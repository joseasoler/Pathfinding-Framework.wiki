Thank you for your interest on testing and troubleshooting the Pathfinding Framework mod. This guide will provide you with some additional information which will help with testing the mod or identifying potential issues.

## Dev Mode actions

After enabling dev mode, certain actions that are useful for debugging pathfinding become available.

### Draw region / draw region links

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/8b503e10-4002-4d50-8f6d-87e09f6d1799)

These two vanilla options can be found by clicking on the "open the view settings" debug button at the top of the window, and then filtering by their names. Enabling both of these options will let you visualize the region below the mouse cursor. RimWorld splits each map into different regions, which are used for optimizing pathfinding. Pathfinding Framework makes some changes to region logic and thus this can be helpful when debugging issues.

### Memory usage estimation

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/5050ceb5-8da8-414d-be2a-26c00ff787b8)

This option can be opened by clicking on the "open debug logging menu" button at the top of the game window and then navigating to Pathfinding Framework > Memory usage estimation. This table estimates the memory used by some of the caches and data structures of the Pathfinding Framework. Although this estimation is not fully accurate, it can be used as a lower bound to the real memory usage.

### Movement costs

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/32017725-3b7c-492a-abe4-3582d5d972dc)

This table is accessible by selecting the "open debug logging menu" button at the top of the game window and then going to Pathfinding Framework > Movement costs. This table lists the path cost of every terrain in the game for every defined movement type.

### Path grid divergence

This option can be found by opening the "open debug logging menu" option at the top of the game window and then selecting Pathfinding Framework > Path grid divergence. This table shows differences between the default path grid calculated by Pathfinding Framework and the vanilla path grid. This table should always be empty, if it has any entries then it is showing that there is a bug.

### Current pawn movement

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/13b66cd3-9af8-4f2b-9a57-28bafcedce0b)

This table is accessible by selecting the "open debug logging menu" button at the top of the game window and then going to Pathfinding Framework > Current pawn movement. It displays detailed information about the movement type selected for each pawn in every map.

## Mod options

Pathfinding Framework has some mod options intended to help with troubleshooting.

### Debug log

The debug log can be enabled in the mod options window. When this option is enabled, Pathfinding Framework will be more verbose in its logs, displaying additional information.

### Log path not found

If you notice pawns which are just standing and are not able to move, this might happen because pathfinding checks are failing for them. In that case, you can enable the log path not found option in the mod options window. This option should only be enabled when actively troubleshooting issues like the one mentioned, as it will also display the logs on legitimate cases in which it is expected that the pathfinding fails.

### Inspector

The inspector option in the mod settings window enables multiple editors which are useful for understanding what is happening in-game.

#### Path costs inspector

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/ebc6c202-d691-4b28-a301-6e96c4334c29)

This inspector can be enabled in-game by holding Ctrl+Shift+Q and hovering over the chosen map position. It displays detailed information about each one of the path costs present in that cell. It also displays the terrain path costs for each one of the movement types in the game.

#### Total movement costs inspector

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/b2502be3-9dac-4884-b984-8dc68a5edb20)

Displays the total path costs for this cell for each movement type currently present in the map. It will also show the path costs of the two vanilla path grids, which can be useful to pinpoint issues.

#### Region inspector

![image](https://github.com/joseasoler/Pathfinding-Framework/assets/3092211/8ae27188-6690-44dc-8375-8ec3ad6e9052)

Shows information about the map region to which the current cell belongs.