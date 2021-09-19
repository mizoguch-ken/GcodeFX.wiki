# <u>Gcode VirtualMachineSettings Macro Call</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsMacroCall](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsMacroCall.gif)

1. G Code program call Gコードプログラム呼出

   Call the program using the registered G code

   登録したGコードによりプログラム呼出を行う

2. M Code program call Mコードプログラム呼出

   Call the program using the registered M code

   登録したMコードによりプログラム呼出を行う



ex)

G Code

```
100 = O1000
101 = TEST
```

M Code

```
100 = O1001
```

Execution code 実行コード

```
O1
G54G0G90
G100A1B2
G101A3B4
M100A5B6
M30

O1000
X#1Y#2
M99

O1001
X#1Y#2
M99

<TEST>
X#1Y#2
M99
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(G100A1B2)
(O1000) 
(X#1Y#2)
X1.0Y2.0 
(M99) 
M99
(G101A3B4)
(<TEST>)
(X#1Y#2)
X3.0Y4.0 
(M99) 
M99
(M100A5B6)
A5.0B6.0 
(O1001) 
(X#1Y#2)
(M99) 
M99
(M30) 
M30
```

