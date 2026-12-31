# uecsOS SDカード・Lua運用リファレンス（Lua_MANUAL.md）

対象リポジトリ: `mhorimoto/uecsOS`（基準: `main` / `BLD:0.5.44` ＋ `libuecs 0.1.1` ORDER/ワイルドカード改修反映想定）  
ターゲット: Teensy 4.1（M304N）

## 1. SDカード上の主要Luaファイル構成

SDカードルート（`/`）に配置される主要スクリプトと役割は以下の通りです．

| ファイル名 | 役割 | 実行タイミング |
| :--- | :--- | :--- |
| `/startup.lua` | 起動時初期化（USBホスト起動，給電，トポロジ解決） | 起動時に1回 |
| `/scheduler.lua` | 本番用の自律環境制御スケジューラ（デフォルト） | 永続Lua VM（`g_lua_main`）上で常駐 |
| `/active_scheduler.txt` | 現在有効なスケジューラファイル名を保持する管理ファイル | 起動時に自動参照・`SCHED <file>` で更新 |
| `/config.lua` | USB物理トポロジと論理デバイス名の対応テーブル（`DEVICE_CONFIG`） | `startup.lua` / `scheduler.lua` から `dofile` |
| `/device_manager.lua` | トポロジ自動バインド（`init_devices()`）および高水準制御API | `startup.lua` / `scheduler.lua` から `dofile` |

### 1.1 `startup.lua` の起動シーケンス
1. `lcd.setCursor(0, 1)` / `lcd.print(...)` で初期化状態を表示
2. `usb.begin()` → `usb.power(true)` で USBホスト起動と5Vバスパワー給電開始
3. `delay(1500)` で USBハブ・デバイスの列挙完了を待機
4. `dofile("config.lua")` と `dofile("device_manager.lua")` を読み込み
5. `init_devices()` を実行し，物理パスと論理デバイス名をバインド

### 1.2 `config.lua` の定義例
```lua
-- /config.lua : 物理トポロジと論理デバイスの定義テーブル
DEVICE_CONFIG = {
    ["Root-Hub(1)-1"] = {
        name = "RELAY_BOX_A",
        desc = "換気・ファン系統"
    },
    ["Root-Hub(1)-4-1"] = {
        name = "RELAY_BOX_B",
        desc = "灌水・電磁弁系統"
    }
}
return {
    show_ip = true,
    show_status = true,
    show_version = true
}
```

### 1.3 `device_manager.lua` の提供関数
`config.lua` 読み込み後に `dofile("device_manager.lua")` すると以下が使えます．

| 関数 | 説明 |
| :--- | :--- |
| `init_devices()` | `usb.info()` を走査し，`DEVICE_CONFIG[d.path]` に一致する準備完了デバイスを `DEV_SLOTS[name] = d.id` に登録 |
| `relay_set(dev_name, pin, state)` | 論理名指定でピンを即時制御（内部で `usb.ft_pin(slot, pin, state)` を呼び出し） |
| `relay_pulse(dev_name, pin, duration_ms)` | 論理名指定で非ブロッキングパルス駆動（内部で `usb.ft_pulse(slot, pin, duration_ms)` を呼び出し） |

## 2. スケジューラ（`scheduler.lua`）の構造

永続Lua VM上で以下の周期コールバックが自動呼び出しされます．

- `exec1sec()`：1秒周期（ハートビート点滅など）
- `exec10sec()`：10秒周期（環境計測値の判定・制御出力・フェイルセーフ）
- `exec1min()`：1分周期（定期レポート・稼働時間やメモリ使用量の出力）

### 最小テンプレート
```lua
dofile("config.lua")
dofile("device_manager.lua")
init_devices()

-- UECS受信スロット登録 (例: InAirTemp, 10秒周期)
-- Room=1, Region=1, Order=1, Priority=15, Lifespan=10秒
uecs.publish("R", "InAirTemp", 1, 1, 1, 15, 0.0, 1, 1, 10)

local TARGET_TEMP = 25.0

function exec1sec()
end

function exec10sec()
    local temp_val, is_valid = uecs.get("InAirTemp", 1, 1, 1)
    if is_valid then
        if temp_val >= TARGET_TEMP then
            relay_pulse("RELAY_BOX_A", "d0", 3000)
        end
    else
        -- 通信途絶・寿命切れ時は安全側に倒す
    end
end

function exec1min()
    print("Uptime: " .. tostring(uecs.uptime()) .. " sec")
    print("Lua Memory: " .. tostring(luamem()) .. " bytes")
end
```

## 3. シリアル / UDP シェルコマンド一覧

大文字・小文字は区別されません．前後空白はトリムされます．

### 3.1 スケジューラ運用コマンド（永続VM）
| コマンド | 動作 | 出力例 |
| :--- | :--- | :--- |
| `SCHED` | 現在アクティブなスケジューラを表示 | `Active scheduler: scheduler.lua` |
| `SCHED <filename>` | 永続VMを破棄・再生成して指定ファイルに切替．成功時は `/active_scheduler.txt` を更新し次回起動時にも反映 | `Ok - scheduler switched to <filename>` / `Error - failed to load <filename>` |
| `SCHED STOP` | スケジューラを停止し，接続済みの全 FT232H デバイスへ `allOff()` を実行 | `Ok - all relays forced OFF` |

### 3.2 ファイル・編集・単発実行コマンド（使い捨てVM）
| コマンド | 動作 |
| :--- | :--- |
| `DIR` | SDカードルート `/` のファイル・ディレクトリ一覧を表示 |
| `LOAD <filename>` | SDカード上のファイルを編集バッファ（`lua_program`）へ読込 |
| `SAVE <filename>` | 編集バッファの内容をSDカードへ保存 |
| `LIST` | 編集バッファを行番号付きで表示 |
| `NEW` | 編集バッファを全消去 |
| `RUN` | 編集バッファを新規使い捨てVMで実行（`LUA_MASKCOUNT = 10000`） |
| `<行番号> <Luaコード>` | 編集バッファの指定行を追加・上書き |
| `<行番号>` | 編集バッファの指定行を削除 |
| （上記以外の入力） | 入力行を即時実行モード（使い捨てVM）で `luaL_dostring` 実行 |

### 3.3 シリアルシェル固有のキー操作
- `Ctrl+C`（ASCII 3）：スケジューラを強制停止（`[OS] Scheduler Stopped by Ctrl+C.`）し，入力バッファをクリア
- `Backspace`：1文字削除
- `Enter`：コマンド実行

### `LOAD`/`RUN` と `SCHED` の使い分け
- **`LOAD <file>` → `RUN`**：デバッグや単発テスト用（使い捨てVMで動作）．
- **`SCHED <file>`**：本番の定期制御ロジック切替用（永続VMで常駐し，`/active_scheduler.txt` に記憶）．

## 4. Lua から利用可能な API（`lua_registry.cpp` 基準）

### 4.1 登録モジュール（テーブル）
`uecs`，`lcd`，`i2c`，`usb`，`sd`，`eeprom`

代表的に利用している関数例（各 `lua_hw_*.cpp` / `libuecs.cpp` に実装）:
- **UECS (`uecs.*`)**
  - `uecs.publish(...)`：送受信スロット登録（例: `uecs.publish("R", "InAirTemp", room, region, order, priority, init_val, ... , lifespan)`）
  - `uecs.get(ccmtype [, room [, region [, order]]])`：有効な最新値と真偽値を返す（`value, is_valid`）．該当なし・寿命切れ時は `nil, false`．
    - `libuecs 0.1.1`（`226a380`）＋ `l_uecs_get()` ワイルドカード修正後：`room` / `region` / `order` は `0`（または省略時 `0`）でワイルドカード扱い．`order == 0` の場合は `priority` が最も小さい（高優先度）有効スロットを選択．
  - `uecs.uptime()`：稼働秒数を取得
- **USB (`usb.*`)**
  - `usb.begin()`：USBホスト初期化
  - `usb.power(bool)`：5Vバスパワー給電ON/OFF
  - `usb.info()`：接続済みデバイスのテーブル配列（`d.ready`, `d.id`, `d.path`）を返す
  - `usb.ft_pin(slot, pin, state)`：FT232H ピン即時制御
  - `usb.ft_pulse(slot, pin, duration_ms)`：FT232H 非ブロッキングパルス駆動
- **LCD (`lcd.*`)**
  - `lcd.setCursor(x, y)`，`lcd.print(str)`

### 4.2 グローバル関数
- **System**：`print`，`dofile`（SD対応差し替え），`reset`，`digitalWrite`，`digitalRead`，`delay`，`luamem`
- **LCD / I2C / USB（グローバル互換）**：`lcd_init`，`lcd_print`，`lcd_clear`，`lcd_setCursor`，`i2c_begin`，`i2c_read`，`i2c_write`，`usb_begin`，`usb_write`，`usb_read`

## 5. よくある確認手順

1. **接続デバイスの物理パス確認**：シリアルシェルで `for _,d in ipairs(usb.info()) do print(d.id, d.ready, d.path) end` 等を実行し，`config.lua` の `DEVICE_CONFIG` に反映する．
2. **スケジューラ切替テスト**：まず `SCHED test.lua` で切り替えて動作確認し，問題なければ本番名（`scheduler.lua` 等）に反映する．
3. **緊急停止**：シリアル接続中なら `Ctrl+C`，またはシリアル/UDPシェルから `SCHED STOP`（全リレー強制OFF）を実行する．
4. **電源・書き込み後の注意**：ファームウェア変更時は `BLD:` バージョンを起動ログで確認し，`active_scheduler.txt` が想定のファイルを指しているかチェックする．
