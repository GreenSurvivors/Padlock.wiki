## Transfer from Lockette or LockettePro

**TL;DR: You can safely switch from Lockette and LockettePro to Padlock.**
Signs are compatible. But usage, commands and permissions are only similar.

Code wise all the code handling import from Lockette(Pro) is depricated and may get removed in the future.
However, it will not happen any time soon and even may stay very well forever in.
If this ever changes, it will get preliminary announced.

Convert from Lockette or LockettePro to Padlock checklist

1. **Permissions - Much the same**  
   Players have permission to lock a chest and edit their chest sign by default. Admin permissions are available on
   the [permission page](https://github.com/GreenSurvivors/Padlock/wiki/Permissions).

2. **[Private], [More Users], [Everyone] sign headers**  
   [More Users] signs are not supported anymore. They will get imported and their config will get added to the main
   sign.
   If where using some lock headers other than the default string,
   check [language](https://github.com/GreenSurvivors/Padlock/wiki/lang.yml) and add them to the corresponding legacy
   area. (Very easy to find)  
   All Padlock-headers are purely visual and can get changed or even be empty without breaking the lock at any time!

3. **Config**
   can automatically get imported from LockettePro just set `import-fromLockettePro` to true. Have a look
   into [config page](https://github.com/GreenSurvivors/Padlock/wiki/config.yml)

## Transfer from Padlock to Lockette(Pro)

Most likely to not going to work. Please back up your worlds before updating to Padlock!