# <u>Gcode</u>

## <u>Configuration(minimum) 設定(最小)</u>

1. Select menu bar [Settings] -> [Virtual Machine]  
   メニューバー [設定]->[仮想マシン] を選択  
2. Select the tab of [G Code Group]  
   [Gコードグループ]のタブを選択  
3. Set values from [Group 0] to [Group 30]  
   Separate G code number with [|]  
   Add [@] before the group's initial value  
   [グループ0]から[グループ30]までに値を設定  
   Gコード番号を[|]で区切る  
   グループの初期値の前に[@]を付ける  

e.g.  

```
[Group 0]
4 | 5 | 5.1 | 7.1 | 8 | 9 | 10 | 11 | 27 | 28 | 29 | 30 | 31 | 37 | 39 | 45 | 46 | 47 | 48 | 52 | 53 | 60 | 65 | 92 | 92.1
[Group 1]
@0 | 1 | 2 | 3 | 33
[Group 2]
@17 | 18 | 19
[Group 3]
@90 | 91
[Group 4]
@22 | 23
[Group 5]
@94 | 95
[Group 6]
20 | @21
[Group 7]
@40 | 41 | 42
[Group 8]
43 | 44 | @49
[Group 9]
73 | 74 | 76 | @80 | 81 | 82 | 83 | 84 | 85 | 86 | 87 | 88 | 89
[Group 10]
@98 | 99
[Group 11]
@50 | 51
[Group 12]
66 | @67
[Group 13]
96 | @97
[Group 14]
@54 | 54.1 | 55 | 56 | 57 | 58 | 59
[Group 15]
61 | 62 | 63 | @64
[Group 16]
68 | @69
[Group 17]
@15 | 16
[Group 18]
@40.1 | 41.1 | 42.1
[Group 19]
@40.1 | 41.1 | 42.1
[Group 20]
[Group 21]
[Group 22]
@50.1 | 51.1
[Group 23]
[Group 24]
[Group 25]
[Group 26]
[Group 27]
[Group 28]
[Group 29]
[Group 30]
```

## Test テスト

1. Write G code in editor  
   エディタにGコードを記入  

e.g.  

```
O1
G0G90X0Y0
X100.Y100.
M30
```

2. Fill in the program number in the upper left text box  
   左上のテキストボックスにプログラム番号を記入  

e.g.  

```
O1
```

3. Select menu bar [File] -> [ngc]  
   メニューバー [ファイル]->[ngc] を選択  

## <u>Debug1 デバッグ1</u>

1. Select menu bar [Settings] -> [Virtual Machine]  
   メニューバー [設定]->[仮想マシン] を選択  
2. Select the tab of [Base]  
   [基本]のタブを選択  
3. Check the check box [Debug]  
   チェックボックス [デバッグ] にチェックを付ける  
4. Select menu bar [File] -> [ngc]  
   メニューバー [ファイル]->[ngc] を選択  
5. [***.dbg] [***. dxf] [***. ngc] file is generated in [debug] folder  
   [***. dbg] : Debug file  
   [***. dxf] : DXF file  
   [***. ngc] : Output file  
   [debug] フォルダの中に [***.dbg][***.dxf][***.ngc] ファイルが生成  
   [***.dbg] : デバッグファイル  
   [***.dxf] : DXFファイル  
   [***.ngc] : 出力ファイル  

## <u>Debug2 デバッグ2</u>

1. Select menu bar [Settings] -> [Virtual Machine]  
   メニューバー [設定]->[仮想マシン] を選択  
2. Select the tab of [Base]  
   [基本]のタブを選択  
3. Check the check box [Debug]  
   チェックボックス [デバッグ] にチェックを付ける  
4. Select the tab of [Option]  
   [オプション]のタブを選択  
5. Check the check box [Debug JSON]  
   チェックボックス [デバッグ JSON] にチェックを付ける  
6. Select menu bar [File] -> [ngc]  
   メニューバー [ファイル]->[ngc] を選択  
7. [***.dbg] [***. dxf] [***. ngc] file is generated in [debug] folder  
   [***. dbg] : Debug file(JSON)  
   [***. dxf] : DXF file  
   [***. ngc] : Output file  
   [debug] フォルダの中に [***.dbg][***.dxf][***.ngc] ファイルが生成  
   [***.dbg] : デバッグファイル(JSON)  
   [***.dxf] : DXFファイル  
   [***.ngc] : 出力ファイル  
8. Open [debugger] -> [index.html] in the [web] folder  
   [web] フォルダの中の [debugger]->[index.html] を開く  
9. [***. dbg] Select file  
   [***. dbg] ファイルを選択  

