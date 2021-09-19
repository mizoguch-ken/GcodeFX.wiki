# <u>Gcode VirtualMachineSettings Coordinate</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsCoordinate](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsCoordinate.gif)

1. Coordinate system settings 座標系の設定

   Set the initial value for the text box

   When the check box is selected, the numerical value including the coordinate system is output.

   テキストボックスには初期値を設定

   チェックボックスをONにすると、座標系を含めた数値が出力される

ex)

Mechanical Origin

```
[OFF] X[ 10.0]
[OFF] Y[ 10.0]
[OFF] Z[100.0]
```

Execution code 実行コード

```
O1
G54G0G90
X0Y0Z90
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X0Y0Z90) 
X0.0Y0.0Z90.0
(M30) 
M30
```



Mechanical Origin

```
[ ON] X[ 10.0]
[ ON] Y[ 10.0]
[ ON] Z[100.0]
```

Execution code 実行コード

```
O1
G54G0G90
X0Y0Z90
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X0Y0Z90) 
X10.0Y10.0Z190.0 
(M30) 
M30
```

