# GitHub AI Researcher — 2026-12-12

> 調査対象はtemesotejam所有の公開リポジトリのみ。元リポジトリへの書き込みは行いません。

- 公開リポジトリ数: 122
- 今回更新したプロフィール: 5
- プロフィール生成エラー: 0
- 横断分析に使ったプロフィール: 120（最大120件）

# 公開リポジトリ横断レポート

## 1. 全体像

本レポートは、提示された**109件のプロフィール**を対象とします。公開リポジトリ総数122件のうち、残る13件は今回の資料にプロフィールがなく、評価対象外です。プロフィールの確信度は中・低が多く、README由来の説明とソースで確認された実装が混在しています。

中心的な領域は、**組み込みロボティクス・制御・センサー計測**です。AtomS3Rのリアクションホイール実験、Pico系の飛行制御、水上艇の航法、GNSS/UWB/RealSenseなど、実機やセンサーの計測を制御・解析へつなぐプロジェクトが目立ちます。設計上の共通傾向は、制御とセンサー取得の分離、遅延・品質・異常状態の記録、安全停止、ログを用いた再現・比較です。ただし、同じ名称の制御方式や部品が複数リポジトリにあっても、同一実装・同等性能とは限りません。

もう一つの大きな群は、**ブラウザーを操作・可視化・実験環境にするツール**です。WebUSBによるファームウェア書き込み、RealSense表示・SLAM、画像アノテーション、ファイル操作、ゲーム・シミュレーションなどが含まれます。加えて、Cart-PoleやAcrobot等の強化学習、物理モデルのシミュレーション、教材・ナレッジベースもあります。プロフィールが不明または低確信のリポジトリも含まれるため、件数や実装の成熟度を厳密に比較する資料ではありません。

## 2. 再利用できる技術資産

以下は提示資料で具体的なパスが挙げられたものを中心に整理しています。READMEのみの記述はその旨を示します。

| 資産 | 内容と出典 |
|---|---|
| **遅延・IMU取得監査** | 制御処理と計測を分け、処理遅延やIMU取得状況を追跡する部品。`temesotejam/rw-walker-motion-control/src/control_latency.h`、`temesotejam/atoms3r-amplitude-control-development/src/imu_manager.cpp`、`temesotejam/atoms3r-amplitude-control-development/src/imu_acquisition_audit.h`。類似部品が複数のAtomS3R系リポジトリにあるが、同一実装かは未確認。 |
| **反転検出を使う制御状態機械** | 角速度反転を複数サンプルで確認し、条件に応じてβを復帰させる制御。`temesotejam/atoms3r-amplitude-control-v46al-r2-stable/src/beta_turn_fast_controller.h`、`temesotejam/atoms3r-amplitude-control-v46al-r2-stable/src/beta_phase_controller.h`。README・プロフィール上の説明と実機性能は区別が必要。 |
| **DShot・SBUS処理とフェイルセーフ** | DShot復号・テレメトリー、SBUS異常時の安全状態、UART経由の入力処理など。`temesotejam/pico-copter-fc/firmware/pico_copter/dshot_protocol.hpp`、`temesotejam/pico-copter-fc-esc-telemetry/firmware/pico_copter/dshot_bidir_decode.hpp`、`temesotejam/pico-copter-fc-esc-telemetry/firmware/pico_copter/control.cpp`、`temesotejam/2026_10_28/pico/sbus_uart_bridge.cpp`。移植時はタイミング、ピン配置、停止条件を個別に確認する必要がある。 |
| **動画・ログ・シミュレーションの比較基盤** | 動画とRWLOGの解析・同期に使う部品として、`temesotejam/video-rwlog-angle-analyzer/src/rwlog.js`、`temesotejam/video-rwlog-angle-analyzer/src/analysis.js` が挙げられている。ロッキング機体の基準シミュレーションは `temesotejam/reaction-wheel-rocker-baseline-sim/simulate.py` がCSV時系列を出力するとされる。CSVとログの列・単位・時刻規約は未確認。 |
| **ブラウザー内のセンサー共有・処理** | RealSenseデータ共有の候補として `temesotejam/realsense-web-viewer/src/realsense-sensor-api.js`、SLAM処理として `temesotejam/realsense-browser-slam/src/slam-worker.js` がある。プロファイル上、深度・姿勢データを扱う設計が示されるが、両者の実際の接続は未確認。 |
| **WebUSB DFUと成果物の検証** | SPIKE Prime向けのDFUセットアップ・書き込み・バックアップを扱う群。差分ビルドは `temesotejam/spike-rt-web-toolkit/.github/scripts/incremental-firmware.py`、Windows側のデバイス判定は `temesotejam/spike-rt-dfu-winusb-setup/README.md`、Web書き込み手順は `temesotejam/spike-rt-web-project/README.md` に記載。各ツールの統合済みフローや実機での相互運用は確認されていない。 |
| **航法シミュレーションの部品** | Drift Vector LOS・復帰経路を含む候補として `temesotejam/2026_8_6_2/include/waypoint_nav.hpp` と `temesotejam/2026_8_6_2/src/waypoint_nav.cpp` が挙げられている。別のシミュレーション群にはLOS、円弧ゲート、Hermite補間等のREADME記載があるが、ソース確認なしのものが多い。 |
| **入力診断から安全制御への部品** | DualSense入力レポートの解析候補 `temesotejam/dualsense-input-inspector/app.js` と、制御側の安全設定 `temesotejam/cores3-android-dualsense-bridge/include/control_config.h`。診断結果を制御設定へ直接渡す既存インターフェースは確認できていない。 |

## 3. プロジェクト横断の組み合わせ

以下は**統合済みではなく、提示資料に基づく候補**です。

| 移植元 → 移植先 | 接続案・必要な改修 | 主なリスク |
|---|---|---|
| `realsense-web-viewer` → `realsense-browser-slam` | `src/realsense-sensor-api.js` の配信イベントを `src/main.js` または `src/slam-worker.js` の深度入力へ接続する。メッセージ形式、深度単位、時刻・座標系の変換を先に定義する。 | 共通チャネル名の記載だけでは互換性を確認できない。時刻同期やデータ欠落がSLAM結果を損なう可能性がある。 |
| `reaction-wheel-rocker-baseline-sim` → `marker-angle-recorder` / `video-rwlog-angle-analyzer` | `simulate.py` のCSV時系列と、動画・角度・RWLOGを同じ実験記録単位にまとめ、時刻・角度・入力Qを比較する。先に列名、単位、時刻原点の変換仕様を作る。 | ファイル形式やRWLOG版の互換性、測定角度とシミュレーション角度の定義が一致するか不明。 |
| `2026_8_6_2` の航法候補 → `2026_8_6` の艇ファームウェア構成 | `include/waypoint_nav.hpp` / `src/waypoint_nav.cpp` の航法境界を、`2026_8_6` の通信・制御分離構成へ接続し、同じ航路・外乱条件でLOSとDrift Vector LOSを比較する。入力・出力API、座標系、停止条件を合わせる。 | 航法ロジックの実装・正しさはプロフィール上未検証。シミュレーションと実機で単位・座標系・安全動作が異なる可能性がある。 |
| `dualsense-input-inspector` → `cores3-android-dualsense-bridge` | `app.js` の入力解析を用いて軸・ボタンの対応を確認し、`include/control_config.h` のデッドマンや停止条件の設定へ反映する。診断結果を直接自動適用せず、確認済みプロファイルとして受け渡す。 | WebHIDとAndroid Chrome Gamepad APIでは入力経路が異なる。端末依存や誤った入力割当てが安全停止を無効化し得る。 |
| GNSS衛星監視 → XIAO Web監視 | `2026_05_20_gnss_satellite_monitor_akizuki_xiao_esp32s3_sense/src/main.cpp` の衛星情報を、`2026_05_20_xiao_esp32s3_sense_gnss_bno08x_web_monitor/include/GnssManager.h`・`src/GnssManager.cpp`・`src/WebMonitor.cpp` の監視APIへ追加する。APIスキーマと更新周期を定める。 | どちらもREADME記載が中心。NMEA項目の処理状況、メモリ・更新負荷、データ鮮度表示は要確認。 |
| DShot/SBUS資産 → Pico飛行制御の共通テスト | フレーム生成・CRC・SBUS異常系をホスト側テストへ切り出し、`pico-copter-fc` と `pico-copter-fc-esc-telemetry` で同一入力に対する結果を比較する。 | 実装差の詳細や既存テスト構成が提示資料だけでは不足。ハードウェア依存タイミングの試験は別途必要。 |

## 4. 過去と新しい実装の比較

提示資料には**コミットハッシュ、コミット日時、差分比較の根拠がありません**。したがって、リポジトリ間の新旧や進化を断定できません。

限定的に比較できるのは、プロフィールに明記されたバージョン・スナップショットです。

- AtomS3R系では、`atoms3r-amplitude-control-v46ak-stable`、`atoms3r-amplitude-control-v46al-r2-stable`、`atoms3r-mekf-dynamic-validation` などが別々の状態として記載されています。V46akの固定3 ms遅延補償、V46al-R2の反転確認・β回復、MEKF検証スナップショットの説明はありますが、**変更点や性能差はソース差分・実験結果なしには比較不能**です。
- `2025_koudaisai_Robocon` はREADMEにPacketV1からPacketV2への移行と暫定マッピングが記載されています。これは記述上の移行根拠ですが、具体的なコミットや互換性テスト結果は確認できません。
- 水上艇関連の `2026_8_5_2`、`2026_8_5_3`、`2026_8_6` は日付風の名称や構成説明が異なりますが、**名称だけを根拠に時系列・改良関係を判断できません**。

## 5. 新しい研究・開発テーマ

1. **IMU取得・制御遅延の比較ベンチマーク**  
   `control_latency::Profile` と `ImuAcquisitionAudit` の記録項目を照合し、複数ファームウェアで同じ定義の遅延・欠落率を測る。最初の検証は、ログ形式と測定区間の対応表を作り、同一条件で短時間記録を比較すること。

2. **動画・実測・シミュレーションの共通実験パッケージ**  
   `reaction-wheel-rocker-baseline-sim/simulate.py` とRWLOG解析群を接続する。最初にCSV、RWLOG、動画の時刻原点・角度単位を明記した小規模データセットを作り、同期可能性を確認する。

3. **RealSenseのブラウザーセンサーハブをSLAM入力に利用**  
   `realsense-sensor-api.js` とSLAM側入力を結ぶ。最初の検証はセンサー接続ではなく、記録済み深度データを使ったイベント形式・時刻同期の互換試験とする。

4. **航法アルゴリズムの共通シミュレーション比較**  
   LOS、Drift Vector LOS、Dubins復帰等の候補を同じ航路・外乱条件で比較する。まず `2026_8_6_2` の航法APIと各シミュレーターの入力・出力が確認できるかを調べ、共通シナリオを用意する。現状、方式の多くはREADME記載であり、比較結果は存在しない。

5. **入力診断からフェイルセーフまでの検証経路**  
   DualSense診断・レポート解析とCoreS3安全ブリッジを連携する。最初の検証は実機出力を切り離し、入力値、デッドマン解除、通信断、停止ラッチの状態遷移を記録・確認すること。

6. **GNSS測位品質を含む統合モニター**  
   衛星別情報とWeb監視APIを統合する。最初にNMEA項目・更新頻度・欠測時の扱いを整理し、APIで位置と品質情報が同時に古くならないかを確認する。

7. **制御ファームウェアのホスト側故障注入**  
   `2026_8_12` のREADME記載の決定論的検証やログ再生を、艇の通信・制御経路へ適用する案。最初に同リポジトリの実際のテスト入口・故障注入APIを確認し、通信断や重複入力の単体ケースを作る。

## 6. 優先順位付きロードマップ

1. **ソース確認と共通インターフェースの棚卸し**：まず候補資産の実ファイル、テスト、単位、ログ形式を確認する。特に低確信のREADME記載項目は、実装の有無を判定してから統合候補にする。
2. **ログ比較の小さな実験**：リアクションホイールのCSV・RWLOG・動画から、時刻・角度・入力の対応を一件分で検証する。既存の記録・解析資産を活かしやすく、実機改修を伴わない。
3. **入力・通信のホスト側テスト**：DShot/SBUSの異常系やDualSenseの停止状態を、出力を切り離したテストで確認する。安全条件を先に検証できる。
4. **GNSS監視APIの統合試作**：データ形式を揃え、表示と鮮度・欠測状態を検証する。
5. **RealSenseブラウザー接続の互換試験**：記録データでメッセージ形式・時刻同期を確立してからライブ入力へ進む。
6. **航法比較と実機段階移行**：共通シミュレーションで条件を揃え、再現性と安全停止を確認した後に、限定した実機試験を計画する。

## 7. 分析の限界

プロフィールはAI生成の要約を含み、確信度「low」の項目やREADME記載だけの説明が多数あります。ファイルパスが示されていても、本文・呼び出し関係・テスト結果までは今回の資料から確認できないものがあります。特に、航法シミュレーター、強化学習群、複数のGNSS/UWBプロジェクト、いくつかのDFUツールは、実装や動作を独立確認できていません。

実機性能、制御安定性、安全性、ベンチマーク値、リポジトリ間のコード共有、バージョン間の変更履歴は断定できません。次の段階では、統合候補のソースとテスト、ログ仕様、座標系・単位、コミット履歴を直接確認する必要があります。さらに、プロフィールが提示されていない13件については本レポートに含められず、122件全体の網羅的評価には追加資料が必要です。



## 根拠ファイル一覧

- **temesotejam/atoms3r-lateral-energy-control** — [repository](https://github.com/temesotejam/atoms3r-lateral-energy-control)
  - [README.md](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/README.md)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/src/beta_turn_fast_controller.h)
  - [src/control_angle_reference.h](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/src/control_angle_reference.h)
  - [src/control_latency.h](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/src/control_latency.cpp)
  - [site/wheel-work.html](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/site/wheel-work.html)
  - [site/wheel-work.js](https://github.com/temesotejam/atoms3r-lateral-energy-control/blob/main/site/wheel-work.js)
- **temesotejam/2026_10_24_2** — [repository](https://github.com/temesotejam/2026_10_24_2)
  - [README.md](https://github.com/temesotejam/2026_10_24_2/blob/main/README.md)
  - [src/main.ts](https://github.com/temesotejam/2026_10_24_2/blob/main/src/main.ts)
  - [src/entities/mob-model.ts](https://github.com/temesotejam/2026_10_24_2/blob/main/src/entities/mob-model.ts)
  - [src/player/controller.ts](https://github.com/temesotejam/2026_10_24_2/blob/main/src/player/controller.ts)
  - [src/player/controller.test.ts](https://github.com/temesotejam/2026_10_24_2/blob/main/src/player/controller.test.ts)
  - [src/ui/touch-controls.test.ts](https://github.com/temesotejam/2026_10_24_2/blob/main/src/ui/touch-controls.test.ts)
- **temesotejam/pico-copter-fc** — [repository](https://github.com/temesotejam/pico-copter-fc)
  - [README.md](https://github.com/temesotejam/pico-copter-fc/blob/main/README.md)
  - [firmware/pico_copter/control.cpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/control.cpp)
  - [firmware/pico_copter/control.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/control.hpp)
  - [firmware/pico_copter/dshot_bidir_decode.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/dshot_bidir_decode.hpp)
  - [firmware/pico_copter/dshot_config.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/dshot_config.hpp)
  - [firmware/pico_copter/dshot_protocol.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/dshot_protocol.hpp)
  - [firmware/pico_copter/flight_log_ring.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/flight_log_ring.hpp)
  - [firmware/pico_copter/log_capture_gate.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/log_capture_gate.hpp)
  - [firmware/pico_copter/sbus_parser.hpp](https://github.com/temesotejam/pico-copter-fc/blob/main/firmware/pico_copter/sbus_parser.hpp)
- **temesotejam/pico-bluejay-configurator** — [repository](https://github.com/temesotejam/pico-bluejay-configurator)
  - [README.md](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/README.md)
  - [firmware/pico_bluejay_passthrough/4Way.cpp](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/4Way.cpp)
  - [firmware/pico_bluejay_passthrough/4Way.h](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/4Way.h)
  - [firmware/pico_bluejay_passthrough/ESC_Serial.cpp](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/ESC_Serial.cpp)
  - [firmware/pico_bluejay_passthrough/ESC_Serial.h](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/ESC_Serial.h)
  - [firmware/pico_bluejay_passthrough/Global.cpp](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/Global.cpp)
  - [firmware/pico_bluejay_passthrough/onewire_receive.pio](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/onewire_receive.pio)
  - [firmware/pico_bluejay_passthrough/onewire_transmit.pio](https://github.com/temesotejam/pico-bluejay-configurator/blob/main/firmware/pico_bluejay_passthrough/onewire_transmit.pio)
- **temesotejam/spike-rt-web-toolkit** — [repository](https://github.com/temesotejam/spike-rt-web-toolkit)
  - [README.md](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/README.md)
  - [apps/assignments/PID_Line_Tracer/PID_Line_Tracer.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer/PID_Line_Tracer.c)
  - [apps/assignments/PID_Line_Tracer/PID_Line_Tracer.h](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer/PID_Line_Tracer.h)
  - [apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.h](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.h)
  - [apps/assignments/PID_Line_Tracer_V2/usb_serial.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2/usb_serial.c)
  - [.github/scripts/incremental-firmware.py](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/scripts/incremental-firmware.py)
  - [.github/scripts/create-assignment.py](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/scripts/create-assignment.py)
  - [.github/workflows/build-and-deploy.yml](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/workflows/build-and-deploy.yml)
  - [apps/myapp/myapp.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/myapp/myapp.c)
  - [apps/myapp/project.json](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/myapp/project.json)
  - [apps/assignments/README.md](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/README.md)
- **temesotejam/uno-r3-4esc-dshot300** — [repository](https://github.com/temesotejam/uno-r3-4esc-dshot300)
  - [README.md](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/README.md)
  - [UnoR3_Potentiometer_4ESC_DShot300/UnoR3_Potentiometer_4ESC_DShot300.ino](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/UnoR3_Potentiometer_4ESC_DShot300/UnoR3_Potentiometer_4ESC_DShot300.ino)
  - [web/app.mjs](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/web/app.mjs)
  - [web/stk500.mjs](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/web/stk500.mjs)
  - [web/tests/flash.test.mjs](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/web/tests/flash.test.mjs)
  - [.github/workflows/build-arduino.yml](https://github.com/temesotejam/uno-r3-4esc-dshot300/blob/main/.github/workflows/build-arduino.yml)
- **temesotejam/2026_10_28** — [repository](https://github.com/temesotejam/2026_10_28)
  - [README.md](https://github.com/temesotejam/2026_10_28/blob/main/README.md)
  - [pico/sbus_uart_bridge.cpp](https://github.com/temesotejam/2026_10_28/blob/main/pico/sbus_uart_bridge.cpp)
  - [arduino/UnoR3_UART_DShot300/UnoR3_UART_DShot300.ino](https://github.com/temesotejam/2026_10_28/blob/main/arduino/UnoR3_UART_DShot300/UnoR3_UART_DShot300.ino)
  - [tests/check_protocol.py](https://github.com/temesotejam/2026_10_28/blob/main/tests/check_protocol.py)
  - [CMakeLists.txt](https://github.com/temesotejam/2026_10_28/blob/main/CMakeLists.txt)
  - [.github/workflows/build.yml](https://github.com/temesotejam/2026_10_28/blob/main/.github/workflows/build.yml)
  - [.github/workflows/build_uno.yml](https://github.com/temesotejam/2026_10_28/blob/main/.github/workflows/build_uno.yml)
- **temesotejam/pico-copter-fc-esc-telemetry** — [repository](https://github.com/temesotejam/pico-copter-fc-esc-telemetry)
  - [README.md](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/README.md)
  - [firmware/pico_copter/control.cpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/control.cpp)
  - [firmware/pico_copter/control.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/control.hpp)
  - [firmware/pico_copter/dshot_bidir_decode.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/dshot_bidir_decode.hpp)
  - [firmware/pico_copter/dshot_config.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/dshot_config.hpp)
  - [firmware/pico_copter/dshot_protocol.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/dshot_protocol.hpp)
  - [firmware/pico_copter/sbus_parser.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/sbus_parser.hpp)
  - [firmware/pico_copter/flight_log_ring.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/flight_log_ring.hpp)
  - [firmware/pico_copter/log_capture_gate.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/log_capture_gate.hpp)
  - [firmware/pico_copter/motor_mix_scaling.hpp](https://github.com/temesotejam/pico-copter-fc-esc-telemetry/blob/main/firmware/pico_copter/motor_mix_scaling.hpp)
- **temesotejam/rw-walker-3d-dynamics** — [repository](https://github.com/temesotejam/rw-walker-3d-dynamics)
  - [README.md](https://github.com/temesotejam/rw-walker-3d-dynamics/blob/main/README.md)
- **temesotejam/2026_10_22** — [repository](https://github.com/temesotejam/2026_10_22)
  - [README.md](https://github.com/temesotejam/2026_10_22/blob/main/README.md)
  - [game.js](https://github.com/temesotejam/2026_10_22/blob/main/game.js)
  - [index.html](https://github.com/temesotejam/2026_10_22/blob/main/index.html)
  - [styles.css](https://github.com/temesotejam/2026_10_22/blob/main/styles.css)
  - [.github/workflows/deploy-pages.yml](https://github.com/temesotejam/2026_10_22/blob/main/.github/workflows/deploy-pages.yml)
- **temesotejam/hydrofoil-boat-control-archive** — [repository](https://github.com/temesotejam/hydrofoil-boat-control-archive)
  - [README.md](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/README.md)
  - [day1/control/include/app_config.h](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/control/include/app_config.h)
  - [day1/control/include/bno_reader.h](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/control/include/bno_reader.h)
  - [day1/control/include/control_state.h](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/control/include/control_state.h)
  - [day1/control/include/data_types.h](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/control/include/data_types.h)
  - [day1/control/platformio.ini](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/control/platformio.ini)
  - [day1/communication/platformio.ini](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day1/communication/platformio.ini)
  - [day2/control/include/app_config.h](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/day2/control/include/app_config.h)
  - [scripts/host_tests.py](https://github.com/temesotejam/hydrofoil-boat-control-archive/blob/main/scripts/host_tests.py)
- **temesotejam/atoms3r-motor-inertia-test** — [repository](https://github.com/temesotejam/atoms3r-motor-inertia-test)
  - [README.md](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/README.md)
  - [src/main.cpp](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/src/main.cpp)
  - [src/protocol.h](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/src/protocol.h)
  - [src/web_page.h](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/src/web_page.h)
  - [platformio.ini](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/platformio.ini)
  - [tools/analyze_response.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tools/analyze_response.py)
  - [tools/analyze_position_response.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tools/analyze_position_response.py)
  - [tests/test_analysis.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tests/test_analysis.py)
  - [tests/test_protocol.cpp](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tests/test_protocol.cpp)
  - [docs/position_response_20261016.md](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/docs/position_response_20261016.md)
  - [tools/embed_web.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tools/embed_web.py)
  - [tools/verify_publication.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tools/verify_publication.py)
  - [tools/package_release.py](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/tools/package_release.py)
  - [.github/workflows/build-pages.yml](https://github.com/temesotejam/atoms3r-motor-inertia-test/blob/main/.github/workflows/build-pages.yml)
- **temesotejam/atoms3r-zero-cross-fixed-100ms-test** — [repository](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/beta_turn_fast_controller.h)
  - [src/control_latency.h](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/control_latency.cpp)
  - [src/control_math_cache.h](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/control_math_cache.h)
  - [src/main.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/main.cpp)
  - [src/experiment_runner.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/experiment_runner.cpp)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/imu_manager.cpp)
  - [src/white_marker_tracker.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/white_marker_tracker.cpp)
  - [src/roller485_manager.cpp](https://github.com/temesotejam/atoms3r-zero-cross-fixed-100ms-test/blob/main/src/roller485_manager.cpp)
- **temesotejam/smart-annotator** — [repository](https://github.com/temesotejam/smart-annotator)
  - [README.md](https://github.com/temesotejam/smart-annotator/blob/main/README.md)
  - [ai.js](https://github.com/temesotejam/smart-annotator/blob/main/ai.js)
  - [app.js](https://github.com/temesotejam/smart-annotator/blob/main/app.js)
- **temesotejam/robot-core-arena** — [repository](https://github.com/temesotejam/robot-core-arena)
  - [README.md](https://github.com/temesotejam/robot-core-arena/blob/main/README.md)
  - [src/main.js](https://github.com/temesotejam/robot-core-arena/blob/main/src/main.js)
  - [src/bindings.js](https://github.com/temesotejam/robot-core-arena/blob/main/src/bindings.js)
  - [src/combat.js](https://github.com/temesotejam/robot-core-arena/blob/main/src/combat.js)
  - [src/customize.js](https://github.com/temesotejam/robot-core-arena/blob/main/src/customize.js)
  - [src/data.js](https://github.com/temesotejam/robot-core-arena/blob/main/src/data.js)
- **temesotejam/youtube-video-fetcher** — [repository](https://github.com/temesotejam/youtube-video-fetcher)
  - [README.md](https://github.com/temesotejam/youtube-video-fetcher/blob/main/README.md)
  - [cloudflare-fetch/src/fetch.js](https://github.com/temesotejam/youtube-video-fetcher/blob/main/cloudflare-fetch/src/fetch.js)
  - [scripts/fetch_request.py](https://github.com/temesotejam/youtube-video-fetcher/blob/main/scripts/fetch_request.py)
  - [scripts/fetch_transcript.py](https://github.com/temesotejam/youtube-video-fetcher/blob/main/scripts/fetch_transcript.py)
  - [scripts/fetch_video.py](https://github.com/temesotejam/youtube-video-fetcher/blob/main/scripts/fetch_video.py)
  - [scripts/run_audio_transcription_request.py](https://github.com/temesotejam/youtube-video-fetcher/blob/main/scripts/run_audio_transcription_request.py)
- **temesotejam/atoms3r-free-foot-amplitude-control** — [repository](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control/blob/main/src/beta_turn_fast_controller.h)
  - [src/control_latency.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control/blob/main/src/control_latency.cpp)
  - [src/control_math_cache.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control/blob/main/src/control_math_cache.h)
- **temesotejam/atoms3r-free-foot-amplitude-control-04725-stable** — [repository](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable)
  - [README.md](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/README.md)
  - [src/control_latency.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/control_latency.cpp)
  - [src/control_math_cache.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/control_math_cache.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/beta_turn_fast_controller.h)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/beta_phase_controller.h)
  - [src/mekf6.cpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/mekf6.cpp)
  - [src/mekf6.hpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/mekf6.hpp)
  - [src/imu_i2c_transport.cpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/imu_i2c_transport.cpp)
  - [src/web_ui.cpp](https://github.com/temesotejam/atoms3r-free-foot-amplitude-control-04725-stable/blob/main/src/web_ui.cpp)
- **temesotejam/realsense-browser-slam** — [repository](https://github.com/temesotejam/realsense-browser-slam)
  - [README.md](https://github.com/temesotejam/realsense-browser-slam/blob/main/README.md)
  - [src/main.js](https://github.com/temesotejam/realsense-browser-slam/blob/main/src/main.js)
  - [src/depth-source.js](https://github.com/temesotejam/realsense-browser-slam/blob/main/src/depth-source.js)
  - [src/slam-worker.js](https://github.com/temesotejam/realsense-browser-slam/blob/main/src/slam-worker.js)
  - [src/render.js](https://github.com/temesotejam/realsense-browser-slam/blob/main/src/render.js)
- **temesotejam/research-break-arcade** — [repository](https://github.com/temesotejam/research-break-arcade)
  - [README.md](https://github.com/temesotejam/research-break-arcade/blob/main/README.md)
  - [drift.js](https://github.com/temesotejam/research-break-arcade/blob/main/drift.js)
  - [factions-v10.js](https://github.com/temesotejam/research-break-arcade/blob/main/factions-v10.js)
  - [factions-v11.js](https://github.com/temesotejam/research-break-arcade/blob/main/factions-v11.js)
  - [factions-v12.js](https://github.com/temesotejam/research-break-arcade/blob/main/factions-v12.js)
  - [factions-v13.js](https://github.com/temesotejam/research-break-arcade/blob/main/factions-v13.js)
  - [.github/workflows/pages.yml](https://github.com/temesotejam/research-break-arcade/blob/main/.github/workflows/pages.yml)
  - [rover.html](https://github.com/temesotejam/research-break-arcade/blob/main/rover.html)
  - [rover.js](https://github.com/temesotejam/research-break-arcade/blob/main/rover.js)
- **temesotejam/realsense-web-viewer** — [repository](https://github.com/temesotejam/realsense-web-viewer)
  - [README.md](https://github.com/temesotejam/realsense-web-viewer/blob/main/README.md)
  - [src/realsense-sensor-api.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/realsense-sensor-api.js)
  - [src/sensor-api-test.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/sensor-api-test.js)
  - [src/browser-depth.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/browser-depth.js)
  - [src/browser-pointcloud.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/browser-pointcloud.js)
  - [src/t265-webusb.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/t265-webusb.js)
  - [relay/cloudflare-worker/src/index.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/relay/cloudflare-worker/src/index.js)
  - [src/realsense-sensor-client.js](https://github.com/temesotejam/realsense-web-viewer/blob/main/src/realsense-sensor-client.js)
- **temesotejam/atoms3r-camera-webui-oneshot-stable** — [repository](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable)
  - [README.md](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/README.md)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/beta_turn_fast_controller.h)
  - [src/imu_acquisition_audit.h](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/imu_acquisition_audit.h)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/imu_manager.cpp)
  - [src/imu_manager.h](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/imu_manager.h)
  - [platformio.ini](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/platformio.ini)
  - [src/mekf6.cpp](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/mekf6.cpp)
  - [src/web_ui.cpp](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/web_ui.cpp)
  - [src/config.h](https://github.com/temesotejam/atoms3r-camera-webui-oneshot-stable/blob/main/src/config.h)
- **temesotejam/atoms3r-foot-angle-tracker** — [repository](https://github.com/temesotejam/atoms3r-foot-angle-tracker)
  - [README.md](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/README.md)
  - [src/main.cpp](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/main.cpp)
  - [src/camera_driver.cpp](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/camera_driver.cpp)
  - [src/camera_driver.h](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/camera_driver.h)
  - [include/app_config.h](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/include/app_config.h)
  - [include/vision_types.h](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/include/vision_types.h)
  - [src/foot_angle_estimator.cpp](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/foot_angle_estimator.cpp)
  - [src/white_marker_tracker.cpp](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/white_marker_tracker.cpp)
  - [platformio.ini](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/platformio.ini)
  - [web/index.html](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/web/index.html)
  - [calibration/foot_angle_v1.json](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/calibration/foot_angle_v1.json)
  - [docs/foot-angle-calibration-v1.md](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/docs/foot-angle-calibration-v1.md)
  - [src/white_marker_tracker.h](https://github.com/temesotejam/atoms3r-foot-angle-tracker/blob/main/src/white_marker_tracker.h)
- **temesotejam/atoms3r-amplitude-control-v46al-r2-stable** — [repository](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable)
  - [README.md](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/README.md)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/src/imu_manager.cpp)
  - [src/imu_manager.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/src/imu_manager.h)
  - [src/imu_acquisition_audit.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/src/imu_acquisition_audit.h)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46al-r2-stable/blob/main/src/beta_turn_fast_controller.h)
- **temesotejam/atoms3r-amplitude-control-development** — [repository](https://github.com/temesotejam/atoms3r-amplitude-control-development)
  - [README.md](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/README.md)
  - [src/imu_manager.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/imu_manager.h)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/imu_manager.cpp)
  - [src/imu_acquisition_audit.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/imu_acquisition_audit.h)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/beta_turn_fast_controller.h)
  - [src/previous_peak_control_correction.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/previous_peak_control_correction.h)
  - [docs/V46AL_R2_PREVIOUS_PEAK_ACTIVE_CONTROL.md](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/docs/V46AL_R2_PREVIOUS_PEAK_ACTIVE_CONTROL.md)
  - [src/bmi270_timing_reader.h](https://github.com/temesotejam/atoms3r-amplitude-control-development/blob/main/src/bmi270_timing_reader.h)
- **temesotejam/atoms3r-visual-pose-tracker** — [repository](https://github.com/temesotejam/atoms3r-visual-pose-tracker)
  - [README.md](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/README.md)
  - [src/main.cpp](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/src/main.cpp)
  - [src/camera_driver.cpp](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/src/camera_driver.cpp)
  - [include/app_config.h](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/include/app_config.h)
  - [include/aruco_dictionary.h](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/include/aruco_dictionary.h)
  - [include/vision_types.h](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/include/vision_types.h)
  - [src/white_marker_tracker.h](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/src/white_marker_tracker.h)
  - [src/white_marker_tracker.cpp](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/src/white_marker_tracker.cpp)
  - [src/camera_driver.h](https://github.com/temesotejam/atoms3r-visual-pose-tracker/blob/main/src/camera_driver.h)
- **temesotejam/atoms3r-amplitude-control-v46ak-stable** — [repository](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable)
  - [README.md](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/README.md)
  - [src/imu_acquisition_audit.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/imu_acquisition_audit.h)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/imu_manager.cpp)
  - [src/imu_manager.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/imu_manager.h)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/beta_turn_fast_controller.h)
  - [src/mekf6.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/mekf6.cpp)
  - [src/mekf6.hpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/mekf6.hpp)
  - [src/experiment_runner.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/experiment_runner.cpp)
  - [src/psram_logger.cpp](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/src/psram_logger.cpp)
  - [tools/convert_rwlog_to_csv.py](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/tools/convert_rwlog_to_csv.py)
  - [docs/rwlog_format.md](https://github.com/temesotejam/atoms3r-amplitude-control-v46ak-stable/blob/main/docs/rwlog_format.md)
- **temesotejam/atoms3r-mekf-dynamic-validation** — [repository](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation)
  - [README.md](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/README.md)
  - [src/imu_acquisition_audit.h](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/imu_acquisition_audit.h)
  - [src/imu_manager.cpp](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/imu_manager.cpp)
  - [src/imu_manager.h](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/imu_manager.h)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/beta_phase_controller.h)
  - [src/beta_turn_fast_controller.h](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/beta_turn_fast_controller.h)
  - [src/bmi270_timing_reader.h](https://github.com/temesotejam/atoms3r-mekf-dynamic-validation/blob/main/src/bmi270_timing_reader.h)
- **temesotejam/reaction-wheel-v58-experiment-firmware** — [repository](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware)
  - [README.md](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/README.md)
  - [firmware/src/beta_phase_controller.h](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/src/beta_phase_controller.h)
  - [firmware/src/beta_turn_fast_controller.h](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/src/beta_turn_fast_controller.h)
  - [firmware/src/imu_manager.h](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/src/imu_manager.h)
  - [firmware/src/imu_manager.cpp](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/src/imu_manager.cpp)
  - [firmware/src/main.cpp](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/src/main.cpp)
  - [firmware/README.md](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/README.md)
  - [firmware/tools/analyze_v58.py](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/tools/analyze_v58.py)
  - [firmware/tools/convert_rwlog_to_csv.py](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/tools/convert_rwlog_to_csv.py)
  - [firmware/tools/analyze_v57.py](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/tools/analyze_v57.py)
  - [firmware/tools/analyze_v57b.py](https://github.com/temesotejam/reaction-wheel-v58-experiment-firmware/blob/main/firmware/tools/analyze_v57b.py)
- **temesotejam/personal-browser-os** — [repository](https://github.com/temesotejam/personal-browser-os)
  - [README.md](https://github.com/temesotejam/personal-browser-os/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/personal-browser-os/blob/main/app.js)
  - [c-ide/app.js](https://github.com/temesotejam/personal-browser-os/blob/main/c-ide/app.js)
  - [c-ide/runtime-worker.js](https://github.com/temesotejam/personal-browser-os/blob/main/c-ide/runtime-worker.js)
  - [c-ide/compiler-worker.mjs](https://github.com/temesotejam/personal-browser-os/blob/main/c-ide/compiler-worker.mjs)
  - [python-ide/app.js](https://github.com/temesotejam/personal-browser-os/blob/main/python-ide/app.js)
  - [python-ide/worker.js](https://github.com/temesotejam/personal-browser-os/blob/main/python-ide/worker.js)
  - [sw.js](https://github.com/temesotejam/personal-browser-os/blob/main/sw.js)
  - [manifest.webmanifest](https://github.com/temesotejam/personal-browser-os/blob/main/manifest.webmanifest)
- **temesotejam/Strata** — [repository](https://github.com/temesotejam/Strata)
  - [README.md](https://github.com/temesotejam/Strata/blob/main/README.md)
  - [app/desktop/scripts/stage-control.py](https://github.com/temesotejam/Strata/blob/main/app/desktop/scripts/stage-control.py)
  - [app/host/src/lib/composer-model.ts](https://github.com/temesotejam/Strata/blob/main/app/host/src/lib/composer-model.ts)
  - [app/host/src/lib/custom-models.ts](https://github.com/temesotejam/Strata/blob/main/app/host/src/lib/custom-models.ts)
  - [app/host/src/lib/model-icons.ts](https://github.com/temesotejam/Strata/blob/main/app/host/src/lib/model-icons.ts)
  - [app/desktop/src-tauri/src/main.rs](https://github.com/temesotejam/Strata/blob/main/app/desktop/src-tauri/src/main.rs)
- **temesotejam/rw-walker-motion-control** — [repository](https://github.com/temesotejam/rw-walker-motion-control)
  - [README.md](https://github.com/temesotejam/rw-walker-motion-control/blob/main/README.md)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/beta_phase_controller.h)
  - [src/control_latency.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_latency.cpp)
  - [src/control_setup/foot_support_start.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_setup/foot_support_start.h)
  - [src/control_setup/run_settings.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_setup/run_settings.h)
  - [src/imu_manager.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/imu_manager.h)
  - [src/bmi270_timing_reader.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/bmi270_timing_reader.h)
  - [platformio.ini](https://github.com/temesotejam/rw-walker-motion-control/blob/main/platformio.ini)
- **temesotejam/layer-workbench** — [repository](https://github.com/temesotejam/layer-workbench)
  - [README.md](https://github.com/temesotejam/layer-workbench/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/layer-workbench/blob/main/app.js)
  - [scripts/audit_3mf_scene.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_3mf_scene.py)
  - [scripts/audit_native_3mf_edit_ownership.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_native_3mf_edit_ownership.py)
  - [scripts/audit_native_3mf_instance_placement.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_native_3mf_instance_placement.py)
  - [scripts/prepare-find-space.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-find-space.mjs)
  - [scripts/prepare-camera-fit.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-camera-fit.mjs)
  - [scripts/prepare-viewer-transform-history.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-viewer-transform-history.mjs)
  - [scripts/adapt-orcawasm-v2.5.0.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/adapt-orcawasm-v2.5.0.py)
- **temesotejam/atoms3r-camera-pipeline** — [repository](https://github.com/temesotejam/atoms3r-camera-pipeline)
  - [README.md](https://github.com/temesotejam/atoms3r-camera-pipeline/blob/main/README.md)
  - [docs/INVESTIGATION_PLAN.md](https://github.com/temesotejam/atoms3r-camera-pipeline/blob/main/docs/INVESTIGATION_PLAN.md)
  - [docs/BASELINE_SOURCE_MAP.md](https://github.com/temesotejam/atoms3r-camera-pipeline/blob/main/docs/BASELINE_SOURCE_MAP.md)
- **temesotejam/m5stack-mobile-robot** — [repository](https://github.com/temesotejam/m5stack-mobile-robot)
  - [README.md](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/README.md)
  - [src/estimation/AttitudeEkf.h](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/src/estimation/AttitudeEkf.h)
  - [src/estimation/AttitudeEkf.cpp](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/src/estimation/AttitudeEkf.cpp)
  - [src/drivers/GoPlus2Driver.h](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/src/drivers/GoPlus2Driver.h)
  - [src/drivers/GoPlus2Driver.cpp](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/src/drivers/GoPlus2Driver.cpp)
  - [src/main.cpp](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/src/main.cpp)
  - [platformio.ini](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/platformio.ini)
  - [.github/workflows/deploy-pages.yml](https://github.com/temesotejam/m5stack-mobile-robot/blob/main/.github/workflows/deploy-pages.yml)
- **temesotejam/pcb-workbench** — [repository](https://github.com/temesotejam/pcb-workbench)
  - [README.md](https://github.com/temesotejam/pcb-workbench/blob/main/README.md)
  - [site/project-model.js](https://github.com/temesotejam/pcb-workbench/blob/main/site/project-model.js)
  - [site/assembly-evidence-model.js](https://github.com/temesotejam/pcb-workbench/blob/main/site/assembly-evidence-model.js)
  - [library/browser-independent-review-project.js](https://github.com/temesotejam/pcb-workbench/blob/main/library/browser-independent-review-project.js)
  - [library/catalog.test.ts](https://github.com/temesotejam/pcb-workbench/blob/main/library/catalog.test.ts)
  - [compose.yaml](https://github.com/temesotejam/pcb-workbench/blob/main/compose.yaml)
  - [package.json](https://github.com/temesotejam/pcb-workbench/blob/main/package.json)
  - [projects](https://github.com/temesotejam/pcb-workbench/blob/main/projects)
  - [scripts](https://github.com/temesotejam/pcb-workbench/blob/main/scripts)
  - [docs](https://github.com/temesotejam/pcb-workbench/blob/main/docs)
- **temesotejam/matlab-simulink-stm32-nucleo** — [repository](https://github.com/temesotejam/matlab-simulink-stm32-nucleo)
  - [README.md](https://github.com/temesotejam/matlab-simulink-stm32-nucleo/blob/main/README.md)
  - [docs/setup-nucleo-f446re-r2026b.md](https://github.com/temesotejam/matlab-simulink-stm32-nucleo/blob/main/docs/setup-nucleo-f446re-r2026b.md)
  - [docs/troubleshooting.md](https://github.com/temesotejam/matlab-simulink-stm32-nucleo/blob/main/docs/troubleshooting.md)
  - [downloads/nucleo_f446re_blink_project_r2026b.zip](https://github.com/temesotejam/matlab-simulink-stm32-nucleo/blob/main/downloads/nucleo_f446re_blink_project_r2026b.zip)
- **temesotejam/triple-formation-battle** — [repository](https://github.com/temesotejam/triple-formation-battle)
  - [README.md](https://github.com/temesotejam/triple-formation-battle/blob/main/README.md)
  - [index.html](https://github.com/temesotejam/triple-formation-battle/blob/main/index.html)
  - [.github/workflows/pages.yml](https://github.com/temesotejam/triple-formation-battle/blob/main/.github/workflows/pages.yml)
- **temesotejam/mast3r-photo-to-3d** — [repository](https://github.com/temesotejam/mast3r-photo-to-3d)
  - [README.md](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/README.md)
  - [docs/app.js](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/docs/app.js)
  - [docs/motion-viewer.js](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/docs/motion-viewer.js)
  - [docs/video.js](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/docs/video.js)
  - [docs/viewer.js](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/docs/viewer.js)
  - [experiments/coaster/private_input.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/experiments/coaster/private_input.py)
  - [reconstruct.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/reconstruct.py)
  - [reconstruct_video.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/reconstruct_video.py)
  - [video_methods.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/video_methods.py)
  - [video_depth.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/video_depth.py)
  - [video_monst3r.py](https://github.com/temesotejam/mast3r-photo-to-3d/blob/main/video_monst3r.py)
- **temesotejam/technical-knowledge-public** — [repository](https://github.com/temesotejam/technical-knowledge-public)
  - [README.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/README.md)
  - [mkdocs.yml](https://github.com/temesotejam/technical-knowledge-public/blob/main/mkdocs.yml)
  - [docs/index.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/docs/index.md)
  - [articles/loe-lup8a-gas-spring-conversion.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/loe-lup8a-gas-spring-conversion.md)
  - [articles/egpu-reconnection-functional-check.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/egpu-reconnection-functional-check.md)
  - [articles/esc-diagnostic-layer-separation.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/esc-diagnostic-layer-separation.md)
  - [articles/firmware-backup-restore-verification.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/firmware-backup-restore-verification.md)
  - [articles/pdf-compatibility-and-content-verification.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/pdf-compatibility-and-content-verification.md)
  - [articles/pcb-pad-center-vs-copper-outline.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/pcb-pad-center-vs-copper-outline.md)
  - [articles/matlab-pico-support-and-realtime-boundaries.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/matlab-pico-support-and-realtime-boundaries.md)
- **temesotejam/unitcam-programmer** — [repository](https://github.com/temesotejam/unitcam-programmer)
  - [README.md](https://github.com/temesotejam/unitcam-programmer/blob/main/README.md)
  - [main.c](https://github.com/temesotejam/unitcam-programmer/blob/main/main.c)
  - [tusb_config.h](https://github.com/temesotejam/unitcam-programmer/blob/main/tusb_config.h)
  - [usb_descriptors.c](https://github.com/temesotejam/unitcam-programmer/blob/main/usb_descriptors.c)
  - [CMakeLists.txt](https://github.com/temesotejam/unitcam-programmer/blob/main/CMakeLists.txt)
  - [.github/workflows/build.yml](https://github.com/temesotejam/unitcam-programmer/blob/main/.github/workflows/build.yml)
- **temesotejam/yokai2-sinuchi-YuQR** — [repository](https://github.com/temesotejam/yokai2-sinuchi-YuQR)
  - [README.md](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/app.js)
  - [index.html](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/index.html)
  - [catalog.js](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/catalog.js)
  - [manko/boss_dex/あやとりさま.webp](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/manko/boss_dex/%E3%81%82%E3%82%84%E3%81%A8%E3%82%8A%E3%81%95%E3%81%BE.webp)
  - [flag_female/セーラーニャン.webp](https://github.com/temesotejam/yokai2-sinuchi-YuQR/blob/main/flag_female/%E3%82%BB%E3%83%BC%E3%83%A9%E3%83%BC%E3%83%8B%E3%83%A3%E3%83%B3.webp)
