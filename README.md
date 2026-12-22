# JumpyClient downloads

JumpyClient is a client-side Fabric mod for Minecraft, made for DonutSMP streamers.
Website: https://www.jumpyclient.com

**Get the newest version:** open [Releases](../../releases/latest) and download the jar for your Minecraft version
(`JumpyClientV4-<version>.jar`), then put it in your `mods` folder with Fabric API.

From release 1.0.6 on, JumpyClient updates itself: it downloads new versions from here and installs them
when you close the game. You can turn that off in the JumpyClient menu: Settings > Updates > Auto-update.

Every release has a `latest.json` signed with JumpyClient's update key. The mod only installs a jar
whose signature and checksum match, so a changed or fake file is never installed.

This repository only holds the downloads. The source code is private.
