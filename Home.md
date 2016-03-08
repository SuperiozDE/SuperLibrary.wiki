## Installation

Welcome to the SuperLibrary wiki! This page is for those, who want to use newer versions of the library. There are three different library parts.
Add following code to your pom.xml to use them:

**Repository**

```XML
<repository>
  <id>superiozde-repo</id>
  <url>http://www.superioz.de/private/repository/public/</url>
</repository>
```
**Dependency**

For Bukkit/Spigot:
```XML
<dependency>
  <groupId>de.superioz.library</groupId>
  <artifactId>SBukkitLibrary</artifactId>
  <version>1.0.0</version>
</dependency>
```
For Bungeecord:
```XML
<dependency>
  <groupId>de.superioz.library</groupId>
  <artifactId>SBungeeLibrary</artifactId>
  <version>1.0.0</version>
</dependency>
```
For Java:
```XML
<dependency>
  <groupId>de.superioz.library</groupId>
  <artifactId>SJavaLibrary</artifactId>
  <version>1.0.0</version>
</dependency>
```

## Initialisation

Now you can start using them. If you use the Bukkit Library you have to initialise it in your onEnable method like this:
```Java
@Override
public void onEnable(){
  BukkitLibrary.initFor(this);

  // Only if you want to use protocol (packet) things
  BukkitLibrary.initProtocol();
}
```
If you want to use the Bungeecord part of the library, start like this:
```Java
@Override
public void onEnable() {
  BungeeLibrary.initFor(this);
}
```

