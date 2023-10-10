Thank you for your interest on testing and troubleshooting the Pathfinding Framework mod. This guide will provide you with some additional information which will help with testing the mod or identifying potential issues.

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

Shows information about the map region to which the current cell belongs. RimWorld splits each map into different regions, which are used for optimizing pathfinding. 