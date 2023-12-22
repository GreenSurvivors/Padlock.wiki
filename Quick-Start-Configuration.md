Quick start guide for Padlock. This page will briefly guide you how to configure Padlock.

**1. Edit lang file**    
Some people finds that the plugin is ranting too much while using is doing stuff. Go to the lang file and leave a message empty will prevent message from showing up. For instance:    

    notice.quick-lock=

**2. For server with lower performance, enable cache**    
A server with excessive amount of locks will potentially impact the performance due to lock checking.
Cache system will potentially lower the lock check by creating a temporary cache to record whether a block is locked.
May use with caution.    
Recommended value is:

    cache.seconds: 10    