# EtherCAT with GcodeFX

Private note

※I can not test because I do not have an EtherCAT module

## <u>Make a GcodeFX-SOEM Shared Library</u>

1. Install CMake 2.8.0 or later

2. For Windows, Install Visual Studio

3. For Windows, Install Npcap and check `Install Npcap in WinPcap API-compatible Mode`

4. Download [GcodeFX-SOEM](https://github.com/mizoguch-ken/GcodeFX-SOEM.git)

5. Download and copy [Simple Open EtherCAT Master Library](https://github.com/OpenEtherCATsociety/SOEM.git) to `GcodeFX-SOEM/SOEM` directory

6. For Windows 64bit, x64 Native Tools Command Prompt

   For Windows 32bit, x86 Native Tools Command Prompt

7. `cd GcodeFX-SOEM`
8. `mkdir build`
9. `cd build`
10. `cmake .. -G "NMake Makefiles"`
11. `nmake`

# <u>Load Shared Library and Find Adapter Name</u>

1. Download [GcodeFX](https://github.com/mizoguch-ken/GcodeFX/releases)
2. Make GcodeFX/web/plugins directory
3. Download and copy [Soem.jar](https://github.com/mizoguch-ken/GcodeFXWebPlugins/releases) to GcodeFX/web/plugins
4. Start GcodeFX.jar
5. Edit `soem.load('path/to/gcfxsoem.dll');`
6. Edit `soem.find_adapters();`
7. `Ctrl+Enter`
8. `{...,"Ethernet Device Name":"\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}",...}` is displayed on the status bar

# <u>Acquire slave information</u>

1. Connect EtherCAT module with LAN cable
2. Start GcodeFX.jar
3. Edit `soem.load('path/to/gcfxsoem.dll');`
4. Edit `soem.init(4096);`
5. Edit `soem.start('\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}', 1000000);`
6. Edit `soem.slaveinfo(false, false);`
7. `Ctrl+Enter`

# <u>Test slave outputs</u>

1. Connect EtherCAT module with LAN cable
2. Start GcodeFX.jar
3. Edit `soem.load('path/to/gcfxsoem.dll');`
4. Edit `soem.init(4096);`
5. Edit `soem.start('\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}', 1000000);`
6. Edit `soem.out(2, 0, 1, 1);`
7. `Ctrl+Enter`

# <u>Connect soem and ladders</u>

1. Download and copy [Ladders.jar](https://github.com/mizoguch-ken/GcodeFXWebPlugins/releases) to GcodeFX/web/plugins
2. Connect EtherCAT module with LAN cable
3. Start GcodeFX.jar
4. Edit `soem.load('path/to/gcfxsoem.dll');`
5. Edit `soem.init(4096);`
6. Edit `soem.start('\\Device\\NPF_{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}', 1000000);`
7. Edit `ladders.registerSoemIn('IN0', 2, 0, 1);`
8. Edit `ladders.registerSoemOut('OUT0', 3, 0, 1);`
9. `Ctrl+Enter`
10. `[Menu]` -> `[Extension]` -> `[Ladder]`
11. Click Cell[1,1]
12. `Enter`
13. Edit `ld IN0`
14. Click `OK`
15. `Enter`
16. Edit `out OUT0`
17. Click `OK`
18. `[Menu]` -> `[Tool]` -> `[Connect]`
19. `[Menu]` -> `[Tool]` -> `[Run]`

