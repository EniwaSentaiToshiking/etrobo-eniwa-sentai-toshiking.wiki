## hrp3のバージョン

```
// エミュレーター用includeファイル
INCLUDE("app_common.cfg");

#include "app.h"

DOMAIN(TDOM_APP) {
CRE_TSK( MAIN_TASK,
  { TA_ACT,  0, main_task,   MAIN_PRIORITY,   STACK_SIZE, NULL } ); // <1> CRE_TSK: CREATE_TASK静的にタスクの準備をしておく
CRE_TSK( TRACER_TASK,
  { TA_NULL,  0, tracer_task, TRACER_PRIORITY, STACK_SIZE, NULL }); // <2>

CRE_CYC( TRACER_CYC,
  { TA_NULL, { TNFY_ACTTSK, TRACER_TASK}, 50*1000, 1*1000}); // <3> CREATE_CYCLE: 周期ハンドラ
}

//　時間指定 50 x 1000 μsec = 50 msec  

ATT_MOD("app.o");
ATT_MOD("util.o");
ATT_MOD("Tracer.o");
```


## 旧バージョン hrp2
[公式が参考になる](https://dev.toppers.jp/trac_user/ev3pf/wiki/FAQ)
記入例
```
INCLUDE("app_common.cfg");

#include "app.h"

DOMAIN(TDOM_APP) {
    // コメントは "//"のあとで
    // タスクを設定する方法
    CRE_TSK(MAIN_TASK, { TA_ACT , 0, main_task, TMIN_APP_TPRI + 1, STACK_SIZE, NULL });
    CRE_TSK(BLUETOOTH_TASK  , { TA_NULL, 0, bluetooth_task  , TMIN_APP_TPRI + 2, STACK_SIZE, NULL });
    // 周期ハンドラを設定する方法
    EV3_CRE_CYC(LINE_TRACE_CYCLE, { TA_NULL, 0, line_trace_cycle_handler, 4, 0 });
    EV3_CRE_CYC(START_WAITING_CYCLE, { TA_NULL, 0, start_waiting_cycle_handler, 1000, 0 });


}

ATT_MOD("app.o");
```
```TASK``` と```CYC``` の違いは
```TASK``` は
- 優先度をつけて実行できる
- 基本的に一回しか呼ばれない何回も呼ぶ場合は```act_tsk()``` と ```ter_tsk()```をうまく使う
```CYC``` は
- 優先度がない
- 一度起動したらずっと設定した時間になると呼ばれる
- 初めから起動しない場合は ``` ev3_sta_cyc()``` と ```ev3_stp_cyc()```でその都度うまく起動する