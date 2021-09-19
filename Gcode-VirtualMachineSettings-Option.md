# <u>Gcode VirtualMachineSettings Option</u>

## <u>Screen description 画面説明</u>

![GcodeVirtualMachineSettingsOption](https://raw.githubusercontent.com/wiki/mizoguch-ken/GcodeFX/images/GcodeVirtualMachineSettingsOption.gif)

1. Optimization not implemented 最適化は未実装

2. Extend comments to give them functionality コメントを拡張し、機能を持たせる

   Line comments are made with ";" ラインコメントは[;]で行う

   (MSG,\*\*\*) output a \*\*\* to the console, Get variable value with "$ number"

   (PRINT,\*\*\*) output \*\*\* to the serial, Get variable value with "$ number"

   (NOTIFY,\*\*\*) notify the \*\*\* to javascript(To plugin)

   (JS,\*\*\*) run the javascript of \*\*\*

   M198 ??? (PATH,\*\*\*) external file path = \*\*\*

   

   (MSG,\*\*\*) \*\*\*をコンソールに出力, [$数値]で変数値を取得

   (PRINT,\*\*\*) \*\*\*をシリアル/ファイルに出力, [$数値]で変数値を取得

   (NOTIFY,\*\*\*) \*\*\*をjavascriptに通知(pluginへ)

   (JS,\*\*\*) \*\*\*のjavascriptを実行

   M198 ??? (PATH,\*\*\*) \*\*\*=外部ファイルパス

3. Disable # 3003 and # 3004 #3003と#3004を無効にする

4. Replace # 3006 with M0 #3006をM0に置換

5. Add M3 for S code command only Sコード指令のみの場合M3を追加

6. Convert to code that can be handled by RS274 / NGC and output RS274/NGCで扱えるコードに変換し出力

7. Output the dbg file as a JSON file used by the debugger dbgファイルをデバッガーで使用するJSONファイルにし出力

8. Limit the maximum feed rate for each tool 工具毎に送り速度の最大値を制限

9. Limit the maximum number of revolutions for each tool 工具毎に回転数の最大値を制限

10. Program to be executed before program execution プログラム実行前に行うプログラム

11. Program to be executed for each block execution ブロック実行毎に行うプログラム

12. Program to be performed after the program ends プログラム終了後に行うプログラム



ex)

```
[ ON] Expanded Comments
[OFF] Disable #3003 And #3004
[ ON] Replace #3006 To M0
[ ON] M3 Added When S Instruction Only
[OFF] RS274/NGC
[ ON] Debug JSON
Maximum Feed Rate
[1 = 100]
Maximum Revolutions
[1 = 1000]
Start Execution
[G28Z0]
Block Execution
[   ]
End Execution
[   ]
```

Execution code 実行コード

```
O1
#3003=0
#3004=0
G54G0G90
X0Y0T1M3
(print, #1=1)
;print, #1=2
S3000
G91X10F300
;js, alert('comment')
#3006=1
M30
```

Output code 出力コード

```
O1 
G28Z0.0
(O1)
(#3003=0) 
#3003=0
(#3004=0) 
#3004=0
(G54G0G90)
G54G0G90 
(X0Y0T1M3)
X0.0Y0.0T1M3 
(<print, #1=1>) 
#1=1 
(;print, #1=2)
#1=2 
(S3000) 
M3S1000
(G91X10F300)
G91X10.0F100 
(;js, alert<'comment'>) 
(#3006=1) 
M0 
(M30) 
M30
```

