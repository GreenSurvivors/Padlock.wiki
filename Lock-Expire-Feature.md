DO NOT TURN ON THIS FEATURE UNLESS YOU READ THIS THOROUGHLY!

**Dependency**    
ProtocolLib is strongly recommended, but not required. If the feature is enabled without ProtocolLib, the plugin will work correctly, but signs' \[Private\] line will be ugly.    

**How to Use**    
In order to enable this feature, you need to set `lock-expire` to `true` in config.yml. You should also change relevant config according to your wish.    

**How this works**    
Upon sign is created, the sign's first line is usually \[Private\]. While this feature is enable, the line will become "\[Private\]#created:\<unix time\>". This will allow the plugin to track when a sign is created.
Whenever someone tries to access a lock, if "current time - created time > lock expire time", the lock will become ineffective.
