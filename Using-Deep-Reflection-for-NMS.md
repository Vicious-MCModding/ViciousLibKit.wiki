Ever thought NMS (net.minecraft.server) was annoying and painful? Well good news it still is!

Haha you though this would solve all your problems? Foolish mortal.

DeepReflection is a class provided by ViciousLib that allows for you to use reflection in ways that are less dependent on method nomenclature and more on method position, method parameters, and method returns. This is very useful in the minecraft development space because most vanilla code is obfuscated, meaning a method that actually is "getBlock" in the MC dev space is "a" in the actual server jar. 

# Features
### Class Getter
Calling DeepReflection.get("Block","net.minecraft") will get you the NMS Block class. How useful right? No more getNMS.
The Class Getter system is a powerful tool that locates the server version jar, cycles through all files in said jar, and maps all classes according to their package owner and name. So, if you want a class from NMS, you'd call DeepReflection.get(className, "net.minecraft") to obtain it. If you want it from bukkit, "org.bukkit". You can also get classes from non-minecraft packages such as org.apache.
## ReflectiveObjects
ReflectiveObjects act as a better way to do reflective operations. Using a ReflectiveObject is preferrable to just using java.reflection objects as they provide automation.