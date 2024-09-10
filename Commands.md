# Commands

Main command is /padlock. Aliases are /lock and /lockit

Many commands need the user to select a sign via right click first!

**Table of content:**

- [Help](#help)
- [Info](#info)
- [AddMember](#addmember)
- [RemoveMember](#removemember)
- [AddOwner](#addowner)
- [RemoveOwner](#removeowner)
- [SetAccessType](#setaccesstype)
- [SetConnected](#setconnected)
- [SetTimer](#settimer)
- [SetPassword](#setpassword)
- [ApplyPassword](#applypassword)
- [UpdateDisplay](#UpdateDisplay)
- [Reload](#reload)
- [Version](#Version)
- [Debug](#Debug)
- [UpdateLegacy](#UpdateLegacy)

## Help

| Usage                        | Explanation                                                   |  
|------------------------------|---------------------------------------------------------------|  
| `/padlock help`              | lists all subcommands with their aliases                      |  
| `/padlock help <subcommand>` | shows how to use the subcommand and gives a short explanation |

### Aliases

- `help`

### Permission

`padlock.cmd.help`
  
---  

## Info

[//]: # (Todo link what expiration is)
**Select a sign first!**  
Get information about a lock:

- list all the [owners](#addowner)
- list all the [members](#addmember)
- displays the [access type](#setaccesstype)
- display the [timer](#settimer) if any exits
- display if a sign is expired

### Usage

`/padlock info`

### Aliases

- `info`

### Permission

`padlock.cmd.info` and **additionally**

- has to be **owner**, **member** OR
- have to have the permission `padlock.admin.use`

---  

## AddMember

**Select a sign first!**  
Adds a player to be another member of a lock.  
Note: a player can be an owner **and** a member at **the same time**!

### Usage

- `/padlock addmember <player name>`
- `/padlock addmember <player uuid>`
- `/padlock am <player name>`
- `/padlock am <player uuid>`

### Aliases

- `addmember`
- `am`

### Permission

- `padlock.edit` and be owner of the lock or
- `padlock.admin.edit`

---  

## RemoveMember

**Select a sign first!**  
Removes a player from being a member of a lock.  
Note: a player can be an owner **and** a member at **the same time**!

### Usage

- `/padlock removemember <player name>`
- `/padlock removemember <player uuid>`

### Aliases

- `removemember`
- `rm`

### Permission

- `padlock.edit` and be owner of the lock or
- `padlock.admin.edit`

---  

## AddOwner

**Select a sign first!**  
Adds a player to be another owner of a lock.  
Note: a player can be an owner **and** a member at **the same time**!

### Usage

- `/padlock addowner <player name>`
- `/padlock addowner <player uuid>`

### Aliases

- `addowner`
- `ao`

### Permission

`padlock.admin.edit`
  
---  

## RemoveOwner

**Select a sign first!**  
Removes a player from being an owner of a lock.  
Note: a player can be an owner **and** a member at **the same time**!

### Usage

- `/padlock removeowner <player name>`
- `/padlock removeowner <player uuid>`

### Aliases

- `removeowner`
- `ro`

### Permission

`padlock.admin.edit`
  
---  

## SetAccessType

**Select a sign first!**  
Set how players that are neither owners nor members interact with the locked block:

| access type | explanation                                                                                              |
|-------------|----------------------------------------------------------------------------------------------------------|
| private     | the standard access type: nobody except members and owners are allowed to use / interact with the locked |
| block       |                                                                                                          |
| public      | **everyone** has member access                                                                           |
| donation    | everyone can put items in, but only members and owners can take them out                                 |
| display     | everyone can open and look at the items, but neither put more items in nor take any out                  |
| supply      | everyone can take items out, but only members and owners put any items in                                |  

names of the access types may vary depending on the language file.

### Usage

- `/padlock setaccesstype <access type>`
- `/padlock removeowner <player uuid>`

### Aliases

- `setaccesstype`
- `setaccess`
- `settype`
- `seta`
- `sat`

### Permission

- `padlock.cmd.setaccesstype` and be owner of the lock or
- `padlock.admin.edit`

---  

## SetConnected

**Select a sign first!**  
Set if adjacent locked blocks of the same type should open / close together (doors, trapdoors, fence gates).  
Works together with [timers](#settimer).

### Usage

`/padlock setconnected <bool aka true / false>`

### Aliases

- `setconnected`
- `setc`

### Permission

- `padlock.cmd.setconnected` and be owner of the lock or
- `padlock.admin.edit`

---  

## SetTimer

**Select a sign first!**  
Sets a duration after witch openable blocks (doors, trapdoors, fence gates) should toggle after getting used.
Works together with [connected](#setconnected) blocks to toggle adjacent blocks of the same type.
A duration may be given via ISO-8601 or just adding a time unit behind a number.
A timer duration <= 0 will remove any set timer.

Example:

| input                         | understood as       |
|-------------------------------|---------------------|
| `/padlock timer PT2H15M`      | 2 hours, 15 minutes |
| `padlock timer -PT6H3M`       | removes the timer   |
| `/padlock settimer -PT-6H+3M` | 57 minutes          |
| `/lockit settimer 2t`         | 2 ticks             |
| `/lock timer 13h-12H 8m`      | 1 hour 8 minutes    |
| `/padlock settimer 0`         | removes the timer   |
| `/lock timer -24H 3D-24H`     | 1 day               |
| `lock timer -5`               | removes the timer   |

### Usage

`/padlock settimer <time duration>...`

### Aliases

- `settimer`
- `timer`

### Permission

- `padlock.cmd.setconnected` and be owner of the lock or
- `padlock.admin.edit`

---  

## SetPassword

**Select a sign first!**  
Passwords are another way to grant players member access without having them to add
via [`/padlock addmember <player>`](#addmember).
After one was set everybody, who uses [`/padlock applypassword <password>`](#applypassword) with the right password gets
temporary member
access rights granted.

### Usage

`/padlock setpassword <new password>`

### Aliases

- `setpassword`
- `setpw`

### Permission

`padlock.cmd.setpassword` and be owner of the lock **ADMINS CAN'T DIRECTLY CHANGE PASSWORDS OF SIGNS THEY DON'T OWN!**

---

## ApplyPassword

**Select a sign first!**  
Passwords are another way to grant players member access without having them to add
via [`/padlock addmember <player>`](#addmember).
[After one was set](#setpassword), everybody, who uses `/padlock applypassword <password>` with the right password gets
temporary member
access rights granted.

### Usage

- `/padlock applypassword <password>`
- `/applypassword <password>`

### Aliases

- `applypassword`
- `password`
- `pw`

### Permission

- `padlock.cmd.applypassword`

---

## UpdateDisplay

**Select a sign first!**  
Updates what gets displayed on the sign. This causes the username of all displayed users to update as well as use the latest changes of the language files.

### Usage

`/padlock updatedisplay`

### Aliases

- `updatedisplay`

### Permission

`padlock.cmd.updatedisplay`

---

## Reload

Reloads the config and language files. Since the language data is cached for faster access, it may (should never) take
up to 5 minutes until everything is using the reloaded language data.

### Usage

`/padlock reload`

### Aliases

- `reload`

### Permission

`padlock.cmd.reload`

---

## Version

Prints name and version of this plugin.

### Usage

`/padlock version`

### Aliases

- `version`

### Permission

`padlock.cmd.version`

---

## Debug

Admin tool to print out mostly extra version data.

### Usage

`/padlock debug`

### Aliases

- `debug`

### Permission

`padlock.debug`

---

## UpdateLegacy

**Select a sign first!**  
**__DEPRECATED__**  
Forces the plugin to update a lock sign from Lockette(Pro) signs. This should never be necessary since the plugin should
do this automatically!

### Usage

`/padlock updatelegacy`

### Aliases

- `updatelegacy`

### Permission

`padlock.cmd.updatelegacy`