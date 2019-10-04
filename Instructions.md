When it comes to how supports are processed, there are **physical** and **virtual** support entities. Physical supports are actual vehicles on the map, whereas virtual supports are just spawned in as needed.

**Physical supports**
- Artillery
- CAS Helicopters
- Transport (all types)

**Virtual supports**
- CAS Drones
- CAS Gunships
- CAS Planes

### Zeus Instructions

When adding physical supports, you will need to place the modules on the appropriate vehicles and confirm the dialog options.

When adding virtual supports, you may place the modules anywhere, or on a vehicle related to the support to inherit the defaults in the dialog.

After the support is added, you may use the 'Assign Requesters' module to give specific players access to the support. To use the module with zeus, either place the module on a unit, or anywhere to use the zeus selection feature. If you use the zeus selection feature, you must select all the units you wish to assign, and press the Enter key. Once the unit(s) are selected, a dialog containing all available supports will be shown. Simply select which supports you wish to assign and press confirm.

### Editor Instructions

Each individual module represents a support entity. For physical supports, sync the appropriate vehicle to the module to assign that vehicle on mission start. Virtual support modules do not need to be synced to any vehicles.

To give specific players access to the supports, use the 'Assign Requesters' module. To use the module in the editor, place the module anywhere and sync the desired support modules, then input your desired unit variable names in the 'Assignment List' attribute.

_NOTE: Syncing players to the assignment module was the old method, but it is **NOT** JIP compatible. Use the list attribute instead._

### Player Instructions

To use the supports, open the ACE Self-interaction menu (Default keybind: Ctrl + Windows Key) and hover over the 'Support Services' action, from there you will find the different categories of supports you can choose from.
You may also directly interact with transport vehicles if you are near or inside of one.

- CAS Drones can be controlled as usual from the UAV terminal. You will be given one automatically if you call the request. (This can be disabled in addon options)
- CAS Gunships can be controlled by selecting the green icon on the support menu. This will give you immediate control of the gunner.
