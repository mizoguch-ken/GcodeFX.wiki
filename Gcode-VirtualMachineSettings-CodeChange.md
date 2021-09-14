# <u>Gcode VirtualMachineSettings Code Change</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsCodeChange](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsCodeChange.gif)

1. Program call conversion プログラム呼出変換

   Replace program call number and output

   プログラム呼出番号を置換し出力

   

2. G,M,T,D,H code conversion G,M,T,D,H コード変換

   Replaces and outputs code executed on a virtual machine

   If it is a number, replace the number

   Replace block if it is a character

   When replacing one code with multiple, separate with |

   Suppress output by setting to -1

   仮想機械上で実行されたコードを置換し出力

   数値であれば数値の置換

   文字であればブロックの置換

   1つのコードを複数へ置換する場合は|で区切る

   -１にすることで出力を抑制

   

   ex)

   Program Call

   ```
   O3 = O4
   ```

   G Code

   ```
   65 = -1
   ```

   M Code

   ```
   10 = 11 | T1
   98 = -1
   99 = -1
   ```

   Execution code 実行コード

   ```
   O1
   G54
   #1=10
   #2=20
   G0G90X0Y0M10
   M98P2
   G65P2A1B2
   M98P3
   G65P3A1B2
   M30
   
   O2
   X#1Y#2
   M99
   
   O3
   X#1Y#2
   M99
   ```

   Output code 出力コード

   ```
   O1 
   (O1)
   (G54) 
   G54
   (#1=10) 
   (#2=20) 
   (G0G90X0Y0M10)
   G0G90X0.0Y0.0M11T1 
   (M98P2) 
   (O2)
   (X#1Y#2)
   X10.0Y20.0 
   (M99) 
   (G65P2A1B2) 
   (O2)
   (X#1Y#2)
   X1.0Y2.0 
   (M99) 
   (M98P3) 
   M98P4
   (O3)
   (X#1Y#2)
   (M99) 
   (G65P3A1B2) 
   G65P4A1.0B2.0
   (O3)
   (X#1Y#2)
   (M99) 
   (M30) 
   M30
   
   ```
