# EtherCAT with GcodeFX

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

# <u>Example</u>

use **XMC4800 Relax EtherCAT Kit** And ***EtherCAT APP SSC Slave Example***

web/plugins folder

![plugins](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/plugins.gif)

1. find_adapters

![find_adapters](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/find_adapters.gif)

2. slaveinfo

   ![slaveinfo2](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/slaveinfo2.gif)

3. input

   slave 1, offset 0, mask 0x01

   BUTTON1 is OFF

   ![in1](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/in1.gif)

   slave 1, offset 0, mask 0x01

   BUTTON1 is ON

![in2](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/in2.gif)

slave 1, offset 1, mask 0x01

BUTTON 2 is OFF

![in3](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/in3.gif)

slave 1, offset 0, mask 0x02

BUTTON2 is OFF

![in4](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/in4.gif)

slave 1, offset 0, mask 0x03

BUTTON1 is OFF, BUTTON2 is OFF

![in5](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/in5.gif)

4. output

   slave 1, offset 0, mask 0x01, value 1

   LED1 is ON

![out1](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/out1.gif)

slave 1, offset 0, mask 0x0f, value 0

LED1-LED8 is OFF

![out2](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/out2.gif)

slave 1, offset 1, mask 0x03, value 3

LED2, LED3 is ON

![out3](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/out3.gif)

5. ladders

   register ladders

   ![ladders1](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders1.gif)

   open ladder

   ![ladders2](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders2.gif)

   create test ladder

   ![ladders3](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders3.gif)

   ![ladders4](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders4.gif)

   ![ladders5](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders5.gif)

   connect ladder

   ![ladders6](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders6.gif)

   run ladder

   ![ladders7](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders7.gif)

   BUTTON1 is OFF, LED1 is ON

   ![ladders8](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders8.gif)

   BUTTON1 is ON, LED1 is OFF

   ![ladders9](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/ladders9.gif)