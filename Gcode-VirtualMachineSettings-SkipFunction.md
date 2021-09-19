# <u>Gcode VirtualMachineSettings Skip Function</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsSkipFUnction](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsSkipFunction.gif)

1. Program call when skip function スキップ機能時プログラム呼出

   ON to execute a program call when skip function

   スキップ機能時にプログラム呼び出しを実行する場合はON

2. Program to be called to the program when skip function スキップ機能時プログラムに呼び出すプログラム



ex)

```
[ ON] Skip Function Program Call
[O10] Program Number
```

Execution code 実行コード

```
O1
G54G0G90
X0Y0T1
G91G31X10F10
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X0Y0T1)
X0.0Y0.0T1 
(G91G31X10F10)
G91
G65P10X10.0F10 
(M30) 
M30
```

