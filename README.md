# Smartphone Sensor Calibrator

スマートフォンの内蔵センサをブラウザから確認・校正し、計測データをCSVで保存できるWebアプリです。

ビルドやインストールは不要です。`index.html` だけで動作し、センサ値や校正値は外部サーバーへ送信しません。

## デモ

**[Smartphone Sensor Calibrator を開く](https://n-nagaya.github.io/Smartphone-Sensor/)**

> [!IMPORTANT]
> スマートフォンからHTTPSで開き、画面上の「センサ開始・権限要求」をタップしてください。特にiPhone / iPadでは、ユーザー操作を起点にモーションと姿勢の利用を許可する必要があります。

## 主な機能

- 加速度（重力なし／重力込み）のリアルタイム表示
- 回転速度（ジャイロ）のリアルタイム表示
- 端末姿勢と相対姿勢の表示
- 方位（iOSのコンパス値、またはDeviceOrientationからの推定値）の表示
- 対応端末での照度表示
- 加速度、ジャイロ、姿勢のアプリ内校正
- 直近240サンプルの波形表示
- 端末姿勢の簡易ビュー
- 生値と補正値のCSV記録（最大20,000行）
- 校正値の自動保存、JSON形式での書き出し／読み込み

## 使い方

1. デモをスマートフォンのブラウザで開きます。
2. 「センサ開始・権限要求」をタップし、表示された権限ダイアログを許可します。
3. 端末を軽く動かし、ライブ値や波形が更新されることを確認します。
4. 必要に応じて、端末を静止させて校正を実行します。
5. 「記録開始」をタップして計測し、「記録停止」後にCSVを保存します。

### 校正メニュー

| メニュー | 操作 | 補正内容 |
| --- | --- | --- |
| 加速度：現在姿勢をゼロ | 端末を任意の姿勢で静止 | その姿勢での重力込み加速度をゼロ基準にします |
| 加速度：水平校正 | 画面を上向き・水平にして静止 | x / yを0、zを標準重力加速度（9.80665 m/s²）の基準に補正します |
| ジャイロ：静止ゼロ | 端末を完全に静止 | 静止中の回転速度をオフセットとして差し引きます |
| 姿勢：現在向きを基準 | 基準にしたい向きで実行 | 現在のα / β / γを相対姿勢のゼロにします |
| コンパス確認 8秒 | 端末でゆっくり8の字を描く | 方位の取得数と方向のカバー率を確認します |

校正は端末やOSのセンサ設定そのものを変更するものではなく、このアプリ内で表示・保存する値にオフセット補正を適用します。校正値はブラウザの `localStorage` に保存されます。

## 記録データ

CSVには次の値が記録されます。

| 分類 | 列 |
| --- | --- |
| 時刻 | `iso`, `t_ms` |
| 加速度（重力なし） | `acc_x`, `acc_y`, `acc_z` |
| 加速度（重力込み） | `accg_x`, `accg_y`, `accg_z` |
| 補正後加速度 | `accc_x`, `accc_y`, `accc_z` |
| ジャイロ | `gyro_alpha`, `gyro_beta`, `gyro_gamma` |
| 補正後ジャイロ | `gyroc_alpha`, `gyroc_beta`, `gyroc_gamma` |
| 端末姿勢 | `orient_alpha`, `orient_beta`, `orient_gamma` |
| 相対姿勢 | `orient_rel_alpha`, `orient_rel_beta`, `orient_rel_gamma` |
| 方位 | `heading`, `heading_type`, `heading_accuracy` |
| その他 | `lux`, `interval_ms` |

CSVはモーションイベントと姿勢イベントの受信時に行が追加されます。そのため、同じ時刻付近の値が複数行に分かれる場合があります。また、端末やブラウザが提供しない項目は空欄になります。

## 対応環境と制約

- センサAPIはブラウザ、OS、端末によって対応状況や軸の定義が異なります。
- iOSではSafariとChromeのどちらでも、OSの制約により明示的な権限許可が必要です。
- センサAPIは原則としてHTTPSなどのセキュアコンテキストで利用してください。
- PC、アプリ内ブラウザ、iframe、古いブラウザでは値を取得できないことがあります。
- 照度表示には `AmbientLightSensor` を使用しますが、対応するブラウザは限定的です。
- 方位は、利用可能な場合はiOSの `webkitCompassHeading`、それ以外は端末姿勢のα値から算出した推定値です。
- 姿勢ビューと方位推定は簡易表示です。研究、測量、安全制御など高い精度が必要な用途には、そのまま使用しないでください。
- コンパス値は金属製の机、磁石、スピーカー、充電器などの影響を受けます。値が不安定な場合は周囲から離れて再確認してください。

## ローカルで実行する

```bash
git clone https://github.com/n-nagaya/Smartphone-Sensor.git
cd Smartphone-Sensor
python3 -m http.server 8000
```

`Serving HTTP on ... port 8000` と表示されたら、そのターミナルを開いたまま、同じPCのブラウザで <http://localhost:8000> を開きます。サーバーを停止する場合は、ターミナルで `Ctrl+C` を押します。

`ERR_CONNECTION_REFUSED` が表示された場合はローカルサーバーが起動していません。上記コマンドをもう一度実行し、エラーが表示されていないことと、URLのポート番号が `8000` であることを確認してください。

同じWi-Fi上のスマートフォンからPCのIPアドレスへHTTP接続すると、セキュアコンテキストではないためセンサAPIが動かない場合があります。実機確認にはGitHub PagesなどのHTTPS配信を利用してください。

## 構成

```text
.
├── index.html  # UI、スタイル、センサ処理を含むアプリ本体
└── README.md
```

外部ライブラリ、パッケージマネージャー、ビルド工程は使用していません。

## プライバシー

このアプリの実装には、センサ値を外部へ送信する通信処理はありません。計測データはブラウザのメモリ上に保持され、利用者がCSVとして保存します。校正値のみ同じブラウザの `localStorage` に保存されます。

## 生成AIの利用について / Use of Generative AI

本実装のコードは、Anthropic の生成AI「Claude」を用いて作成しました。
設計方針の決定と内容の確認は n-nagaya が行い、公開内容の責任は n-nagaya が負います。

The code in this repository was written using Claude, a generative AI by Anthropic.
Design decisions and review were carried out by n-nagaya, who takes full responsibility for the published content.
