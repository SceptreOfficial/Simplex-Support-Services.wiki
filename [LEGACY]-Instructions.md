When it comes to how supports are processed, there are **physical** and **virtual** support entities. Physical supports are actual vehicles on the map, whereas virtual supports are just spawned in as needed. With that in mind, physical supports must be synced to a vehicle, but virtual supports require changing the vehicle class name in the module settings.

**Physical supports**
- Artillery
- CAS Helicopters
- Transport (all types)

**Virtual supports**
- CAS Drones
- CAS Gunships
- CAS Planes
- Logistics Airdrops

### Zeus Instructions

When adding physical supports, you will need to place the modules on the appropriate vehicles and confirm the dialog options.

When adding virtual supports, you may place the modules anywhere, or on a vehicle related to the support to inherit the defaults in the dialog.

### Editor Instructions

For physical supports, sync the appropriate vehicle to the module to assign that vehicle on mission start. 
Virtual support modules do not need to be synced to any vehicles, and can be placed anywhere.

Customize the module attributes as you wish.

### Player Instructions

To use the supports, open the ACE Self-interaction menu (Default keybind: Ctrl + Windows Key) and hover over the 'Support Services' action, from there you will find the different categories of supports you can choose from.
You may also directly interact with transport vehicles if you are near or inside of one.

- CAS Drones can be controlled as usual from the UAV terminal. You will be given one automatically if you call the request. (This can be disabled in addon options)
- CAS Gunships can be controlled by selecting the green icon on the support menu. This will give you immediate control of the gunner.

## Advanced Module Attributes

### Access Items

This field lets you designate what inventory items will allow access to the support. Only 1 item needs to be found for the support to be available. Simply add the item class names you wish to check for, separated by commas. If no items are listed, the support will be accessible to everyone.

Example:
```
itemMap,itemRadio,TFAR_anprc152
```

### Access condition

This is code evaluated locally on the requester's machine which must return `true` for the support to be accessible. Players must have an appropriate access item (if defined), AND this condition return true to gain access to the support.

Example using a player variable list:
```sqf
player in [p1,p2,p3,p4]
```

Example for using steam IDs to allow access (Editing note: only works in MP enviroment):
```sqf
getPlayerUID player in ["76561198074176965"]
```

Example of assigning "permissions" via special variable:
```sqf
// Support 'Access Condition'
player getVariable ["myCustomVariable",false]
```

```sqf
// Init for units you want to have access
this setVariable ["myCustomVariable",true,true];
```

### Request Approval Condition

This is code evaluated locally on the requester's machine that must return `true` for requests to be fulfilled. This is useful if you want to restrict certain areas from artillery, or prevent calls too far from an objective.

Passed arguments:
- 0: Request position <ARRAY>

Accepted return values:
- 0: Approval <BOOL>
- 1: Denial reason <STRING>

The denial reason will be appended to the chat message when 'approval' returns `false`.

Here is an example condition of checking blacklist markers to deny artillery strikes:

```sqf
{(_this # 0) inArea _x} count ["noArty_1","noArty_2","noArty_3"] == 0
```

Here's the above example, but with a denial reason:

```sqf
[{(_this # 0) inArea _x} count ["noArty_1","noArty_2","noArty_3"] == 0,"Strike position in blacklisted area."]
```
