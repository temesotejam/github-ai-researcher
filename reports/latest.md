# GitHub AI Researcher — 2026-12-27

> 調査対象はtemesotejam所有の公開リポジトリのみ。元リポジトリへの書き込みは行いません。

- 公開リポジトリ数: 124
- 今回更新したプロフィール: 5
- プロフィール生成エラー: 0
- 横断分析に使ったプロフィール: 120（最大120件）

# 公開リポジトリ横断レポート

## 1. 全体像

**対象範囲はプロフィールが提示された109件／公開リポジトリ総数124件です。残る15件はこの資料に含まれず、全124件を個別に評価したものではありません。** 以下はコンパクトな技術インデックスと10バッチの分析を統合した俯瞰です。記載内容にはソース抜粋で確認されたものとREADME・プロフィール由来のものが混在します。

多く見られるのは、**センサー取得・状態推定・機体制御を組み合わせる組込み／ロボット系**、**シミュレーションと実機計測を往復する実験系**、**ブラウザーで使える可視化・設定・開発ツール**です。具体的には、AtomS3Rのリアクションホイール制御、Pico系の飛行制御、UWB・GNSS・RealSense、船舶のウェイポイント航法、ロボットや制御対象のシミュレーション、SPIKE Hub向け開発・書き込みツールなどが横断して現れます。

設計上の共通傾向は、①入力・通信・状態の検証、②制御とセンサー取得の分離、③ログや診断値を含む観測可能性の確保、④ブラウザーやGitHub Actionsを使った配布・実験の手軽さです。ただし、109件すべてで同じ成熟度ではありません。プロフィールの確信度が低く、README記述やリポジトリ名しか根拠がないものも多いため、実装や実機動作の確認済みとは扱いません。

## 2. 再利用できる技術資産

以下の「実装確認」は提示分析にソースパスと実装内容が示されたもの、「README記載」はプロフィールやREADME由来でコード上の確認が限定的なものです。

- **制御状態機械・遅延計測（実装確認）**  
  AtomS3R系では、角速度反転を複数サンプルで確認し、smoothstepなどでβを復帰させる制御器が繰り返し現れます。`temesotejam/atoms3r-zero-cross-fixed-100ms-test/src/beta_phase_controller.h`、`src/beta_turn_fast_controller.h` と `temesotejam/atoms3r-free-foot-amplitude-control/src/beta_phase_controller.h`、`src/beta_turn_fast_controller.h` が比較候補です。固定容量の遅延計測 `control_latency::Profile` も複数リポジトリにあります（例：`temesotejam/atoms3r-zero-cross-fixed-100ms-test/src/control_latency.h`、`src/control_latency.cpp`）。同名部品が同一実装か、移植可能なAPIかは未確認です。

- **IMU取得・監査・姿勢推定（実装確認とREADME記載が混在）**  
  `temesotejam/atoms3r-amplitude-control-development/src/imu_manager.h`、`src/imu_manager.cpp`、`src/imu_acquisition_audit.h` は、取得担当と消費側を分け、サンプル間隔や配信遅延を監査する例として有力です。姿勢推定では `temesotejam/atoms3r-6dof-mekf` の6軸MEKF、`temesotejam/m5stack-mobile-robot` の `AttitudeEkf`、`temesotejam/ahrs` の推定器群が候補ですが、後二者を含めプロフィール根拠だけのものは式・APIの実ソース確認が必要です。

- **通信境界での検証・復旧**  
  SBUSの安全状態管理とDShot処理は `temesotejam/pico-copter-fc-esc-telemetry/firmware/pico_copter/control.cpp`、`firmware/pico_copter/sbus_parser.hpp`、DShotフレーム処理は `temesotejam/pico-copter-fc` の `dshot::decode_erpm` などが候補です。UWB側では `temesotejam/M5stackCORES3I2CdemoUWB` の16バイト応答検査、`temesotejam/type2dk-uwb-uart` の `include/range_frame.h` と `include/range_stream.h` が挙がります。プロトコル間の互換性は確認されていません。

- **静的Webアプリ、ブラウザー内処理・診断**  
  `temesotejam/github-tavern/app.js` の分類・プレビュー、`temesotejam/yokai2-sinuchi-YuQR/app.js` の日本語検索正規化、`temesotejam/smart-annotator/ai.js` のブラウザー内セグメンテーションは、それぞれ検索・カタログ・画像処理の実例です。`temesotejam/realsense-browser-slam/src/slam-worker.js` は重い深度処理をWorkerへ分離する例として参照できます。共通部品として直接再利用できるかは、依存関係・データ形式の照合が必要です。

- **実験結果の記録・比較**  
  `temesotejam/reaction-wheel-rocker-baseline-sim` はREADME記載のRK4積分と時系列CSV出力、`temesotejam/marker-angle-recorder` はREADME記載の動画・角度CSV・RWLOGのSession ZIP化、`temesotejam/atoms3r-motor-inertia-test` は測定時刻を用いた応答解析が候補です。実験ログを条件・時刻・推定値と結び付ける方向性は複数分野で有用ですが、フォーマットは別々です。

- **配布・開発環境の自動化**  
  `temesotejam/spike-rt-web-project-selected/.github/workflows/build-selected.yml` はREADME等で選択式ビルド・配布の例として示されています。`temesotejam/pico-copter-uf2-builder`、`temesotejam/i26-pico-firmware` にも単体ビルド・UF2配布が記載されていますが、プロフィール上は実装確認が限定的です。

## 3. プロジェクト横断の組み合わせ

以下はすべて**組み合わせの提案であり、統合済みではありません**。

| 移植元 → 移植先 | 接続方法と必要な改修 | 主なリスク |
|---|---|---|
| `atoms3r-amplitude-control-development` → `atoms3r-mekf-dynamic-validation` | `ImuManager`／`ImuAcquisitionAudit` とβ制御を比較し、同じサンプル・ログ条件で切り替えて評価する。型、周期、座標系、FreeRTOSキュー条件を揃える。 | 同名部品でも実装や単位が異なる可能性。ログだけで制御性能を断定できない。 |
| `2026_8_6_2` → `2026_8_6` または `2026_8_5_3` | `boatnav::NavInput` / `navigator.update` を2ノード構成の制御入力へ接続し、既存LOSと比較する。座標系、更新周期、経路指令、通信ペイロードを合わせる。根拠パスは `2026_8_6_2/include/waypoint_nav.hpp`、`src/waypoint_nav.cpp`。 | README記載中心。遅延・GNSS欠測・外乱時の安全動作、実機の操舵限界が未確認。 |
| `type2dk-uwb-uart` → `type2dk-uwb-ranging` | UART測距フレームと測距セッションの鮮度・復旧情報をオフラインログで比較し、共通の観測項目を定義する。 | 通信形式が異なり、現時点で直接接続できる証拠はない。測距条件・時刻基準も照合が必要。 |
| `spike-rt-web-project-selected` → `spike-rt-dfu-winusb-setup` の安全判定設計 | DFU書き込み前の対象機器確認、対象台数制限、失敗時の明示的停止という考え方をWeb書き込み側にも適用する。 | WindowsセットアップツールとWebUSBでは実行環境・権限モデルが異なる。実際のDFU処理を単純移植できるとは限らない。 |
| `cores3-xiao-esp32s3-sense-uart-sd-logger` → `2026_05_21_flutter_gsi_gnss_offline_map_monitor` | ログ側のGNSS／センサー記録とFlutter側の地図表示を、時刻付き状態APIまたはCSV再生でつなぐ。JSONスキーマ、位置座標、時刻基準、オフラインタイルを揃える。 | Flutter側のソースパスが提示されず、API互換性・端末接続方式とも未確認。 |
| `controller-input-diagnostics`／`dualsense-input-inspector` → `cores3-android-dualsense-bridge` | 診断ツールで端末ごとの軸・ボタン対応を記録し、ブリッジの入力プロファイルに反映する。軸範囲、デッドゾーン、デッドマン、停止ラッチを共通テストケースにする。 | OS・ブラウザー・コントローラー接続方式によって入力表現が異なる。安全停止は実機で別途検証が必要。 |
| `reaction-wheel-rocker-baseline-sim` → AtomS3R系制御実験 | 固定条件シミュレーションの予測を、`atoms3r-motor-inertia-test` の測定・制御ログと比較する。モデルの接触条件、慣性、入力Q、単位を対応付ける。 | 基準モデルが実機同定済みとは限らない。シミュレーション一致は歩行成功や安定性の証明ではない。 |

## 4. 過去と新しい実装の比較

提示資料には**コミット履歴・日時を伴う比較材料がありません**。したがって、実装の時系列や「新しい版で改善した」といった結論は出せません。READMEや名前に示された版・用途の差として確認できる範囲に限ります。

- **リアクションホイール制御群：比較可能だが、時系列は未確定。** `atoms3r-amplitude-control-v46ak-stable` はREADMEでV46ak／0.46.36と固定3 ms遅延補償を説明し、`atoms3r-amplitude-control-v46al-r2-stable` はV46al-R2と6-state MEKF等を説明しています。`atoms3r-mekf-dynamic-validation` はV46ajの固定3 ms補償段階のスナップショットとされています。これは記述上の差であり、コミット順、性能改善、挙動の優劣は確認できません。
- **水中翼ボート：保存版の差はREADME記載。** `hydrofoil-boat-control-archive` は1日目のBNO08X IMU方位と2日目のGNSS移動方向を説明しています。円弧上の通過点生成・追従は両日共通との記述ですが、計測結果や変更理由、版の前後関係は提示資料から判断できません。
- **SPIKE Hub書き込み：機能範囲の違いは示されるが派生関係は不明。** `spike-rt-web-project-selected` は選択した1アプリのビルド、`spike-rt-web-project` は複数アプリのカタログ化を説明しています。共有コードやどちらが先かを示す証拠はありません。
- **船舶航法・UWB・ゲーム／Webツールの関連版**も、類似機能や名称から系列を推測できるものはありますが、コミット情報がないため新旧比較はできません。

## 5. 新しい研究・開発テーマ

1. **AtomS3R制御の再現可能な比較ベンチ**  
   複数のβ制御器と遅延計測を同一ログ形式で比較する。最初の検証は、同じ入力列・IMU条件で状態遷移、反転検出時刻、復帰量、処理遅延をオフライン再生すること。実機での効果とは分けて報告する。

2. **姿勢推定器のセンサー条件別評価**  
   `atoms3r-6dof-mekf`、`m5stack-mobile-robot`、`ahrs` の候補を、静止・回転・加速度外乱の共通データで比較する。まず各実装のAPI、座標規約、バイアスモデルをソース確認し、同一データセットの姿勢誤差と計算負荷を測る。

3. **水上艇の航法ロジックをシミュレーションから制御へ接続**  
   `2026_8_6_2` のDrift Vector LOS／Dubins復帰と、2ノード構成の艇ファームウェアを段階的につなぐ。まず実機を動かさず、固定シナリオで経路逸脱、ゲート通過、GNSS欠測時の指令を検証する。ソース・座標規約・フェイルセーフの確認が前提。

4. **センサー記録の共通ログ形式**  
   UWB、GNSS、IMU、RealSense、リアクションホイールの記録を、値・単位・時刻・有効性・診断状態を持つ共通形式で比較可能にする。最初は `type2dk-uwb-uart` と `cores3-xiao-esp32s3-sense-uart-sd-logger` のログを読み取り、欠測・鮮度・時刻差を可視化する試作がよい。

5. **入力診断を安全な操作プロファイルに結び付ける**  
   DualSense診断ツールの観測値をCoreS3ブリッジのプロファイル生成へつなぐ。最初の検証は、コントローラー断、入力ゼロ、非常停止後の再開条件を含む再生テストであり、実機アクチュエーターへの適用はその後に限定する。

6. **ブラウザー内の実験・解析ワークベンチ**  
   `marker-angle-recorder`、`video-rwlog-angle-analyzer`、`personal-browser-os` などの記録・解析・実行系を、動画・CSV・RWLOGの入出力契約を明確にして組み合わせる。まず同一の短いセッションを読み込み、角度系列とログ時刻の対応・エラー表示を検証する。

7. **組込みファームウェアの安全な配布・再現性**  
   Pico UF2配布、SPIKE DFU、ブラウザー書き込みの構成から、ビルド成果物の識別・対象機器確認・書き込み後検査を共通チェックリスト化する。最初は既存Workflowと書き込み手順を実ソースで確認し、成果物ハッシュとビルド条件を記録できるか評価する。

## 6. 優先順位付きロードマップ

1. **まず実ソースと版情報を照合する。** AtomS3R系、船舶航法系、UWB系の主要リポジトリで、README記述と実装、共有部品、コミット順を確認する。特にプロフィールの確信度が低い主張を検証対象にする。
2. **既存ログを使ったオフライン比較を始める。** AtomS3R制御・センサー遅延、UWB測距、GNSS航法のうち、保存データが利用できる系から、共通の時刻・単位・状態指標を定義する。実機改修を伴わず検証を始めやすい。
3. **航法と制御の境界をシミュレーションで接続する。** `2026_8_6_2` の入力・出力と艇側のUART／制御境界を確認し、異常時を含む固定シナリオを用意する。実機接続はシミュレーション結果とフェイルセーフ確認の後。
4. **再利用性が高い計測部品を整理する。** `ImuAcquisitionAudit`、`control_latency::Profile`、ログ処理について、APIと依存関係を比較し、重複が確認された範囲だけ共通化する。
5. **ユーザー入力・書き込み経路を安全側から評価する。** DualSenseブリッジとSPIKE DFU系で、入力断・誤対象・中断・再開条件をテストする。診断ツールの数値をそのまま制御へ渡す前に、停止動作を確認する。
6. **ブラウザー解析ワークベンチを小さく試作する。** 既存ログの読み込み・表示・エクスポートを対象にし、入出力形式の互換性が実証できた場合に限って複数ツールを統合する。

## 7. 分析の限界

- プロフィールは109件分で、**公開リポジトリ124件のうち15件は資料に含まれていません**。全件の列挙・内容確認ではありません。
- プロフィール自体がAI生成の要約を含み、確信度もmedium／lowが多くあります。READMEやリポジトリ名、主言語メタデータ由来の説明は、ソースの実装確認・動作実証と区別しました。
- バッチ分析では一部にパスが示されず、「根拠パス未提示」とされた主張があります。存在を確認できないファイルパスは補っていません。
- コミット履歴、リリース時期、テスト結果、実機ログ、ベンチマーク値が資料にないため、新旧の順序、性能、信頼性、実機での制御成功は評価できません。
- 再利用案はインターフェース、データ形式、単位、座標系、更新周期、ライセンス、依存関係の照合前です。特に組込み制御・モーター出力・DFU書き込みは、安全性を含む個別検証が必要です。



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
- **temesotejam/github-tavern** — [repository](https://github.com/temesotejam/github-tavern)
  - [README.md](https://github.com/temesotejam/github-tavern/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/github-tavern/blob/main/app.js)
  - [card-enricher.js](https://github.com/temesotejam/github-tavern/blob/main/card-enricher.js)
  - [public-pages-client.js](https://github.com/temesotejam/github-tavern/blob/main/public-pages-client.js)
  - [spoken-overview-client.js](https://github.com/temesotejam/github-tavern/blob/main/spoken-overview-client.js)
- **temesotejam/2026_10_24** — [repository](https://github.com/temesotejam/2026_10_24)
  - [README.md](https://github.com/temesotejam/2026_10_24/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/2026_10_24/blob/main/app.js)
  - [index.html](https://github.com/temesotejam/2026_10_24/blob/main/index.html)
  - [styles.css](https://github.com/temesotejam/2026_10_24/blob/main/styles.css)
  - [scripts/fetch-news.mjs](https://github.com/temesotejam/2026_10_24/blob/main/scripts/fetch-news.mjs)
  - [.github/workflows/news.yml](https://github.com/temesotejam/2026_10_24/blob/main/.github/workflows/news.yml)
  - [data/news.json](https://github.com/temesotejam/2026_10_24/blob/main/data/news.json)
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
  - [.github/workflows/build-and-deploy.yml](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/workflows/build-and-deploy.yml)
  - [.github/scripts/incremental-firmware.py](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/scripts/incremental-firmware.py)
  - [apps/assignments/PID_Line_Tracer/PID_Line_Tracer.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer/PID_Line_Tracer.c)
  - [apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.h](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.h)
  - [apps/assignments/PID_Line_Tracer_V2/usb_serial.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2/usb_serial.c)
  - [apps/assignments/PID_Line_Tracer_V2_G_Field/route_distance_observer.h](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2_G_Field/route_distance_observer.h)
  - [apps/myapp/myapp.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/myapp/myapp.c)
  - [apps/myapp/project.json](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/myapp/project.json)
  - [.github/scripts/create-assignment.py](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/scripts/create-assignment.py)
  - [.github/scripts/test-create-assignment.py](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/scripts/test-create-assignment.py)
  - [.github/workflows/create-assignment.yml](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/.github/workflows/create-assignment.yml)
  - [apps/assignments/README.md](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/README.md)
  - [apps/assignments/PID_Line_Tracer/PID_Line_Tracer.h](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer/PID_Line_Tracer.h)
  - [apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.c](https://github.com/temesotejam/spike-rt-web-toolkit/blob/main/apps/assignments/PID_Line_Tracer_V2/PID_Line_Tracer_V2.c)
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
  - [app/desktop/src-tauri/Cargo.toml](https://github.com/temesotejam/Strata/blob/main/app/desktop/src-tauri/Cargo.toml)
  - [app/desktop/package.json](https://github.com/temesotejam/Strata/blob/main/app/desktop/package.json)
- **temesotejam/rw-walker-motion-control** — [repository](https://github.com/temesotejam/rw-walker-motion-control)
  - [README.md](https://github.com/temesotejam/rw-walker-motion-control/blob/main/README.md)
  - [src/beta_phase_controller.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/beta_phase_controller.h)
  - [src/control_latency.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_latency.h)
  - [src/control_latency.cpp](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_latency.cpp)
  - [src/control_setup/foot_support_start.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_setup/foot_support_start.h)
  - [src/control_setup/run_settings.h](https://github.com/temesotejam/rw-walker-motion-control/blob/main/src/control_setup/run_settings.h)
  - [analysis/README.md](https://github.com/temesotejam/rw-walker-motion-control/blob/main/analysis/README.md)
- **temesotejam/layer-workbench** — [repository](https://github.com/temesotejam/layer-workbench)
  - [README.md](https://github.com/temesotejam/layer-workbench/blob/main/README.md)
  - [app.js](https://github.com/temesotejam/layer-workbench/blob/main/app.js)
  - [scripts/audit_3mf_scene.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_3mf_scene.py)
  - [scripts/audit_native_3mf_instance_placement.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_native_3mf_instance_placement.py)
  - [scripts/audit_native_3mf_edit_ownership.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/audit_native_3mf_edit_ownership.py)
  - [scripts/adapt-orcawasm-v2.5.0.py](https://github.com/temesotejam/layer-workbench/blob/main/scripts/adapt-orcawasm-v2.5.0.py)
  - [docs/ENGINE_AUDIT.md](https://github.com/temesotejam/layer-workbench/blob/main/docs/ENGINE_AUDIT.md)
  - [docs/V250_PARITY_LEDGER.md](https://github.com/temesotejam/layer-workbench/blob/main/docs/V250_PARITY_LEDGER.md)
  - [scripts/prepare-camera-fit.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-camera-fit.mjs)
  - [scripts/prepare-find-space.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-find-space.mjs)
  - [scripts/prepare-viewer-transform-history.mjs](https://github.com/temesotejam/layer-workbench/blob/main/scripts/prepare-viewer-transform-history.mjs)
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
  - [site/assembly-evidence-model.js](https://github.com/temesotejam/pcb-workbench/blob/main/site/assembly-evidence-model.js)
  - [site/project-model.js](https://github.com/temesotejam/pcb-workbench/blob/main/site/project-model.js)
  - [library/catalog.test.ts](https://github.com/temesotejam/pcb-workbench/blob/main/library/catalog.test.ts)
  - [compose.yaml](https://github.com/temesotejam/pcb-workbench/blob/main/compose.yaml)
  - [agent/bridge.mjs](https://github.com/temesotejam/pcb-workbench/blob/main/agent/bridge.mjs)
  - [agent/engine.mjs](https://github.com/temesotejam/pcb-workbench/blob/main/agent/engine.mjs)
  - [scripts/fabricate.py](https://github.com/temesotejam/pcb-workbench/blob/main/scripts/fabricate.py)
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
  - [articles/single-pass-bucket-classification.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/single-pass-bucket-classification.md)
  - [articles/affine-transform-order-and-independent-verification.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/affine-transform-order-and-independent-verification.md)
  - [articles/javascript-enum-exact-string-validation.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/javascript-enum-exact-string-validation.md)
  - [articles/esc-diagnostic-layer-separation.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/esc-diagnostic-layer-separation.md)
  - [articles/gcode-opaque-position-preview.md](https://github.com/temesotejam/technical-knowledge-public/blob/main/articles/gcode-opaque-position-preview.md)
  - [.github/workflows/pages.yml](https://github.com/temesotejam/technical-knowledge-public/blob/main/.github/workflows/pages.yml)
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
- **temesotejam/atoms3r-cam-state-estimation** — [repository](https://github.com/temesotejam/atoms3r-cam-state-estimation)
  - [README.md](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/README.md)
  - [include/async_imu.hpp](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/include/async_imu.hpp)
  - [include/clone_imu_ingress.hpp](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/include/clone_imu_ingress.hpp)
  - [include/clone_thermal_imu_ingress.hpp](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/include/clone_thermal_imu_ingress.hpp)
  - [include/control_probe_window.hpp](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/include/control_probe_window.hpp)
  - [include/clone_imu_ingress_freertos.hpp](https://github.com/temesotejam/atoms3r-cam-state-estimation/blob/main/include/clone_imu_ingress_freertos.hpp)
- **temesotejam/multi-camera-recorder** — [repository](https://github.com/temesotejam/multi-camera-recorder)
  - [README.md](https://github.com/temesotejam/multi-camera-recorder/blob/main/README.md)
  - [MultiCameraRecorder/CameraWorker.cs](https://github.com/temesotejam/multi-camera-recorder/blob/main/MultiCameraRecorder/CameraWorker.cs)
  - [MultiCameraRecorder/CameraSelectionWindow.cs](https://github.com/temesotejam/multi-camera-recorder/blob/main/MultiCameraRecorder/CameraSelectionWindow.cs)
  - [MultiCameraRecorder/MainWindow.xaml](https://github.com/temesotejam/multi-camera-recorder/blob/main/MultiCameraRecorder/MainWindow.xaml)
  - [MultiCameraRecorder/MainWindow.xaml.cs](https://github.com/temesotejam/multi-camera-recorder/blob/main/MultiCameraRecorder/MainWindow.xaml.cs)
  - [MultiCameraRecorder/MultiCameraRecorder.csproj](https://github.com/temesotejam/multi-camera-recorder/blob/main/MultiCameraRecorder/MultiCameraRecorder.csproj)
  - [.github/workflows/build-windows.yml](https://github.com/temesotejam/multi-camera-recorder/blob/main/.github/workflows/build-windows.yml)
