# <u>Gcode VirtualMachineSettings Tool Change</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsToolChange](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsToolChange.gif)

1. Program call when changing tools 工具交換時プログラム呼出

   ON to execute a program call when changing tools

   工具交換時にプログラム呼び出しを実行する場合はON

2. Include XY value in tool change program 工具交換時プログラムにXY値を含める

   ON when including the XY value in the program call executed when changing tools

   工具交換時実行するプログラム呼び出しにXY値を含める時はON

3. Program to be called to the program when changing tools 工具交換時プログラムに呼び出すプログラム

4. Tool change with M code Mコードによる工具交換

5. M code number Mコード番号



ex)

```
[ ON] Tool Change Program Call
[OFF] Includes XY
[O10] Program Number
[OFF] Enable Tool Change M Code
[   ] M code number
```

Execution code 実行コード

```
O1
G54G0G90
X10Y10T1
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X10Y10T1)
X10.0Y10.0 
G65P10T1 
(M30) 
M30
```



```
[ ON] Tool Change Program Call
[ ON] Includes XY
[O10] Program Number
[OFF] Enable Tool Change M Code
[   ] M code number
```

Execution code 実行コード

```
O1
G54G0G90
X10Y10T1
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X10Y10T1)
G65P10X10.0Y10.0T1 
(M30) 
M30
```



```
[OFF] Tool Change Program Call
[OFF] Includes XY
[   ] Program Number
[ ON] Enable Tool Change M Code
[  6] M code number
```

Execution code 実行コード

```
O1
G54G0G90
X10Y10T1
X20Y20M6
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X10Y10T1)
X10.0Y10.0 
(X20Y20M6)
X20.0Y20.0T1M6 
(M30) 
M30
```



```
[ ON] Tool Change Program Call
[ ON] Includes XY
[O10] Program Number
[ ON] Enable Tool Change M Code
[  6] M code number
```

Execution code 実行コード

```
O1
G54G0G90
X10Y10T1
X20Y20M6
M30
```

Output code 出力コード

```
O1 
(O1)
(G54G0G90)
G54G0G90 
(X10Y10T1)
X10.0Y10.0 
(X20Y20M6)
M6 
G65P10X20.0Y20.0T1 
(M30) 
M30
```

