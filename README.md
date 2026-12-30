## Snappy Tappy for Fabric 1.20.1

Hold A, then press D to move right. Release D while still holding A to move left again. The same rule applies to forward and backward movement. If both directions arrive in the same game tick, left or forward wins the tie.

Press the **grave accent** key to toggle the feature. Rebind it in Controls or use the optional Mod Menu settings screen. The setting is saved between sessions.

### Installation

Install on the client with Fabric Loader 0.16.14 or newer and [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api). [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu) 7.2.2 is optional. Check server rules before using movement input modifications in multiplayer.

### Credits

Unofficial backport by JustHari01 of [Snappy Tappy by cutebow](https://modrinth.com/mod/snappytappy). Based on [cutebow's MIT-licensed source](https://github.com/cutebow/Snappy-Tappy/tree/af7b746bd790e5495ed0878c71811410588b1e51). [Backport source](https://github.com/JustHari01/SnappyTappy-1.20.1-Fabric-Backport).

### Building

Run `gradle build` with JDK 21 and Gradle 8.14.3. Output in `build/libs` targets Java 17.

AI tools assisted with porting, icon design, testing and documentation.
