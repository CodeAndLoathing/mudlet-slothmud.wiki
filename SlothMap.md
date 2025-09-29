- [Description](#description)
- [Installation](#installation)


# Description

Bandit's SlothMap script and map data

Real time position tracking on Bandit's map data (read-only) and double clicking on map speedwalk.

![screenshot](files/SlothMap.png)

# Installation

1. Make sure MSDP is enabled
   
   ```Navigate to Options -> Preferences -> General```

   Make sure that MSDP is enabled under Game Protocols.
   If you change this setting make sure to click save before closing the settings dialog.

   This is a per-profile setting. If you create new profiles you may have to enable it for those too.

   > [!WARNING]
   > If you change this setting it won't take affect until you reconnect to the mud.
   
2. Uninstall the generic mapper package

   The generic mapper_package comes pre-installed in new profiles but can conflict with Bandit's mapper.
   Uninstall it.

   ```Navigate to Toolbox -> Package Manager```

   Select generic_mapper and click remove package

3. Download Bandit's map script and map data
   1. [SlothMap.xml](https://github.com/CodeAndLoathing/mudlet-slothmud/releases/latest/download/SlothMap.xml)
   2. [bandit_map.dat](https://github.com/CodeAndLoathing/mudlet-slothmud/releases/latest/download/bandit_map.dat)

4. Install package

   ```Navigate to Toolbox -> Package Manager```

   Click install new package and browse to your download of SlothMap.xml

5. Load map data

   ```Navigate to Options -> Preferences -> Mapper```

   By ```Load another map file in...``` click choose map and browse to your download of bandit_map.dat

6. Show map

   If the map is not currently shown 
   ```Navigate to Toolbox -> Show map```

7. Take a step...

   Move in some direction. if all worked, your map should should now show your current location