### Directory Structure
```
Repository
├── Detecters
│   ├── Detecter.h
│   ├── ObjectDetecter.cpp, .h
│   └── ...
├── Devices
│   ├── ~~~~Driver.cpp, .h
│   └── ...
├── Observer
|   ├── CourseMonitor.cpp, .h
|   └── ...
├── RunMethods
│   ├── Commanders
|   |   ├── RunCommander.cpp, .h
|   |   └── ...
│   ├── Status
|   |   ├── CourseRun.cpp, .h
|   |   └── ...
|   ├── RunManager.cpp, .h
│   └── RunPattern.cpp, .h
├── RunStyles
│   ├── RunStyle.h
│   ├── LineTrace.cpp, .h
│   └── ...
├── UI
│   ├── UI.cpp, .h
│   └── ...
├── Utils
│   ├── Filter.cpp, .h
│   └── ...
├── app.cpp
├── app.cfg
├── app.h
└── Makefile.inc
```
--------------------------
### 詳細
* Detecters: 条件検知を提供する (色検知とか，座標検知とか)
* Devices: デバイスの入出力を行う．
* Observer: コース監視，自己位置推定を行う
* RunMethods: 走行状態に応じた走行を実現する
  * Commanders: モータの駆動を指示する
  * Status: 走行状態に応じた走行パターンを生成，管理する．
  * RunManager: 走行する．走行状態を切り替える. **L，Rコースの切り替えはここ！**
* RunStyles: 走行方法を提供する．(ライントレースや，直線走行などの操作量を返す)
* UI: ユーザからの外部入力を受け付ける（タッチセンサなど）
* Utils: 汎用的な計算を行う（PID制御，ローパスフィルタなど）

