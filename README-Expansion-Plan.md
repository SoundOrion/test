# SERVER RACER / SERVER CITY — 監視機能拡張計画

対象: Nomad / Temporal / Kubernetes / 共通データ収集基盤  
基準バージョン: SERVER RACER Temporal v1、SERVER CITY Temporal v1  
作成日: 2026-12-24

## 1. 目的

既存のゲーム型監視アプリを、複数の実行基盤・業務処理基盤を監視できる共通基盤へ発展させる。

- RACERでは車両の速度・煙・停止・復帰によって稼働状況を直感的に把握する。
- CITYではビル・街区・道路・渋滞によって、稼働状態と処理の滞留を把握する。
- DATA FLOWにも将来、同じ監視データを供給できる構成にする。
- Windowsの一体型アプリを維持しつつ、LinuxやKubernetesからもデータを収集・配信できるようにする。
- 正常時の遊び心と、異常時に必要な監視情報を両立する。

基本方針は「平和なときはレースゲーム、何か起きれば監視システム」とする。自動切り替えは利用者が有効・無効を選択できるようにする。

> 本書は今後の開発計画である。現行ソースの動作と、追加実装が必要な機能を区別する。

## 2. 現在の実装状況

| 機能 | 現状 |
|---|---|
| .NET 8 + WebView2のWindowsアプリ | 実装済み |
| Nomad raw_execタスク監視 | 実装済み |
| Temporal Worker監視 | 実装済み |
| Workflow / Activity別監視 | 実装済み |
| 最低Worker数、未検出回数、Backlogしきい値 | 実装済み |
| CSVの生成・外部CSV取得・HTTP取得 | 実装済み |
| デモ、手動CSV再生 | 実装済み |
| RACERの自動レース、異常時復帰、白煙・黒煙 | 実装済み |
| Kubernetes上のTemporal Worker監視 | Temporal API経由で現行構成を利用可能。実環境での検証は未実施 |
| Kubernetes APIによるPod・Deployment監視 | 今後実装 |
| Nomad・Temporal・Kubernetesの同時監視と状態照合 | 今後実装 |
| Linuxコンテナ上の共通収集サービス | 今後実装 |
| DATA FLOWへの共通データ供給 | 今後実装 |

現行版では `Mode` によりデータ取得方式を1つ選択する。異なる監視元を同時に照合する機能はまだない。

現行版の画面には最大64監視枠、RACERのレースデモには最大16台ずつという制限がある。監視履歴は直近1,440時点をメモリに保持し、構成変更時に履歴を再開する。

模擬CSVによる画面動作は確認済み。Windows上の.NET 8ビルド、実際のTemporal・Nomad・Kubernetes環境との接続は別途検証が必要である。

## 3. Kubernetes上のTemporal Workerを監視する

### 3.1 現行版で利用できる構成

Temporal WorkerがWindows、Nomad、Docker、Kubernetesなどのどこで動作していても、Temporal Serverから該当するTask QueueのPoller情報を取得できれば、現在の監視方式を利用できる。

```mermaid
flowchart TD
    subgraph K8S[Kubernetes]
        W[Temporal Worker Pod]
        T[Temporal Server]
        W -->|ポーリング| T
    end
    subgraph Win[Windows監視端末]
        C[C#収集処理]
        F[live.csv]
        R[SERVER RACER]
        S[SERVER CITY]
        C --> F
        C --> R
        F --> S
    end
    C -->|DescribeTaskQueue| T
```

監視端末からTemporal ServerのgRPC接続先に到達でき、対象Namespaceの照会権限があれば、Worker側の追加エージェントやKubernetes APIへのアクセス権限は不要である。

### 3.2 現行設定の例

`WebView2/targets.json` の該当する設定を変更する。ほかの既存項目は維持する。

```json
{
  "Mode": "Temporal",
  "ShowPicker": false,
  "IntervalSeconds": 5,
  "TimeoutSeconds": 15,
  "Parallelism": 8,
  "BrowserFolder": "Browser",
  "CsvFolder": "data",
  "Temporal": {
    "Address": "temporal.example.internal:7233",
    "Namespace": "default",
    "UseTls": true,
    "TaskQueues": ["payment", "report", "batch"],
    "MinimumWorkers": {
      "payment": { "Workflow": 2, "Activity": 3 },
      "report": { "Workflow": 1, "Activity": 0 }
    },
    "WarningSeconds": 120,
    "CriticalSeconds": 300,
    "BacklogWarning": 100,
    "BacklogCritical": 1000,
    "MissingCount": 3,
    "RetainMissingSeconds": 600
  }
}
```

上記は設定例。接続先、TLS、Namespace、Task Queue、最低Worker数、しきい値は実環境に合わせる。実際にAPIキーが必要な場合は、現行版の対応方式に従い起動プロセスの環境変数 `TEMPORAL_API_KEY` を利用する。

- Windows監視端末から到達できるDNS名・ポートを使用する。
- Temporal Serverがクラスタ内部にのみ公開されている場合は、既存の接続経路や社内ネットワーク経由で到達できるようにする。検証目的の接続方法と本番用の接続方法は区別する。
- TemporalのNamespaceとKubernetesのNamespaceは異なる概念として管理する。
- mTLSや独自CAが必要な場合は、現行Temporal版に追加対応が必要である。
- `MinimumWorkers` の各種別に0を指定すると、そのキューの該当種別は監視対象外になる。未指定のキューはWorkflow、Activityを各1枠監視する。
- RACERとCITYを同時起動する場合は、一方をTemporal、もう一方をFileまたはHttpに設定すれば二重のAPI照会を抑えられる。BrowserFolderと書込先はアプリごとに分ける。

### 3.3 現行監視で取得できる情報と限界

| 項目 | 現行Temporal監視 |
|---|---|
| Worker Identity | 取得可能 |
| Task Queue、Workflow / Activity種別 | 取得可能 |
| 検出数、最終ポーリング時刻 | 取得可能 |
| Backlog | APIが返す概算値 |
| Worker消失・復帰 | ポーリング観測から判定 |
| Pod名 | Identityに含まれる場合のみ把握可能 |
| Podの実行・Ready状態 | Kubernetes APIの追加が必要 |
| Podの再起動回数、終了理由 | Kubernetes APIの追加が必要 |
| CPU・メモリ使用量 | メトリクス収集元の追加が必要 |
| Deploymentの展開・更新・Replica数 | Kubernetes APIの追加が必要 |

ポーリング結果には停止済みWorkerが一定期間残ることがある。5秒周期・連続3回の未検出設定でも、プロセス停止から必ず15秒で検出できるわけではない。業務処理の成功率やハング状態も、この情報だけでは断定できない。

Backlogは種別ごとの概算として扱い、同じキュー・種別の各Workerに重複加算しない。RatePerSecondは実測スループットとして扱わない。

## 4. Kubernetesの直接監視を追加する

### 4.1 収集対象

| 優先度 | 対象 | 主な情報 |
|---|---|---|
| 高 | Pod | Phase、Ready、削除状態、Node、所有リソース |
| 高 | Container Status | Running / Waiting / Terminated、再起動回数、停止理由、CrashLoopBackOff |
| 高 | Deployment / ReplicaSet | Desired / Ready / Available Replicas、ローリング更新状況 |
| 中 | StatefulSet / DaemonSet | 各基盤に応じた稼働数と更新状況 |
| 中 | Job / CronJob | 実行中、成功、失敗、完了 |
| 中 | Node | 稼働状態、配置先 |
| 後続 | CPU・メモリ等 | 対応するメトリクス収集元の情報 |

PodのPhaseがRunningでも、コンテナがReadyであることやアプリの業務機能が正常であることは別途確認する。CrashLoopBackOffなどはコンテナの状態・理由として扱う。メトリクス未取得時は「不明」と表示する。

### 4.2 収集方式・認証

- クラスタ外からは接続先と認証情報を設定可能にする。検証用途では利用可能なkubeconfigを使える方式も検討する。
- クラスタ内の収集サービスでは専用ServiceAccountを使用する。
- 対象Namespace、ラベル、Workload名で監視範囲を絞る。
- 読み取り専用RBACを基本にし、必要なリソースに限定したget/list/watch権限を付与する。
- 初期実装は一定周期の取得とし、対象数や負荷に応じてList/Watch方式を検討する。

再起動、削除、スケール操作、ロールアウトなどを行う制御機能は本計画の対象外とする。監視サービスは読み取りと可視化に専念する。

## 5. Nomad・Temporal・Kubernetesの統合監視

### 5.1 監視する層を分ける

| 層 | 監視元 | 確認したいこと |
|---|---|---|
| 実行基盤 | Nomad / Kubernetes | 実行プロセスやコンテナが稼働しているか |
| 業務処理基盤 | Temporal | Workerとしてポーリングできているか |
| 処理負荷 | Temporal / メトリクス | 処理待ちが滞留していないか |
| 監視基盤 | 共通収集サービス | データ取得が正常で情報が新しいか |

NomadとKubernetesは同一環境の必須条件ではない。実行基盤を環境ごとに選び、Temporalの観測と組み合わせる。

### 5.2 Workerと実行基盤の照合

同一の業務Workerを複数の監視元にまたがって把握するため、照合情報を管理する。

- 環境ID、クラスタID、Namespace、Workload、Pod UID、Allocation IDなどを保持する。
- TemporalはNamespace、Task Queue、種別、Identityを保持する。
- IdentityにPod名などの識別情報があれば対応づけの候補とする。
- 可能であればWorker側で一意のIdentityや明示的な対応情報を設定する。
- 同名・再配置・再起動を考慮し、名前の部分一致だけで自動結合しない。
- 照合できない場合は独立した監視対象として残し、対応未確認を表示する。

1 Pod / 1 EXEが複数のTask Queueや種別にポーリングする場合もある。物理的な実行数とTemporalの観測枠数を別集計し、Worker数を重複計上しない。

### 5.3 総合判定の例

| 実行基盤の観測 | Temporalの観測 | 総合判定案 |
|---|---|---|
| Running・Readyを確認 | 最近のポーリングを確認 | 🟢 正常 |
| Running・Readyを確認 | ポーリング更新が継続的に停止 | 🔴 Worker機能異常の疑い |
| 起動中・Pending | 未検出 | 🟡 起動待ち。猶予超過時に昇格 |
| CrashLoopBackOff・異常終了 | 未検出または古い情報 | 🔴 障害 |
| 稼働中 | Backlogが継続増加 | 🟡 処理能力不足の疑い |
| 更新中・計画縮退の根拠あり | Worker減少 | 🟣 更新・縮退中 |
| 新しいPod・Allocationが出現 | Workerの新規登録を確認 | 🟢 新規稼働 |
| APIへの接続断・権限エラー | 観測できない | ⚪ 取得異常・状態未確認 |

統合判定では以下を実装する。

1. APIの失敗を対象Workerの消失として数えない。
2. 観測時刻、取得元、最終正常取得時刻を保持する。
3. ローリングアップデート、Pod置換、オートスケーリングの猶予時間と想定数を設定する。
4. 最低数はサービスの要件から設定する。DeploymentのDesired ReplicasがそのままTemporalの最低Worker数になるとは仮定しない。
5. 障害発生時は判定理由と各監視元の状態を画面に表示する。
6. 復旧は正常観測を一定回数または時間確認してから確定できるようにする。

計画的な停止は、Workloadの状態や明示的なメンテナンス設定などで根拠を確認できる場合に区別する。不明な消失を自動的に計画停止と判定しない。

## 6. 可視化の拡張

### 6.1 SERVER RACER

| 状態・イベント | 表現案 |
|---|---|
| 正常稼働 | 高速走行 |
| 起動待ち・更新遅延 | 減速・白煙 |
| Backlog増加 | 減速・白煙・滞留表示 |
| 障害 | 停止・大きな黒煙・点滅 |
| ローリング更新・計画停止 | ピットイン・整備表示 |
| スケールアウト | 新しい車両がコースに参加 |
| スケールイン | 車両がピットへ退出 |
| 復旧 | 煙が消え、徐々に加速 |
| API取得異常 | 全体に取得エラーと前回取得時刻を表示 |

- Task QueueやWorkload単位の車体カラー、所属ラベル、絞り込みを追加する。
- 全車表示、追跡視点、運転席、自動中継を維持する。
- RACE DEMOは実際の監視対象と車両を対応させる。表示上限を超える場合はヒートやグループに分ける。
- 自動レースは必要なデータが新鮮で、対象が正常な状態を継続した場合に開始する。
- 警告・障害・取得異常時は監視またはBROADCASTへ切り替える。回復後に自動復帰する設定も維持する。
- 全体監視を優先し、速度は引き続き演出値であることを明示する。

### 6.2 SERVER CITY

- ビルや街区をWorkload、Namespace、Task Queueでグループ化する。
- Pod・Allocationの詳細は選択したビルや街区の詳細欄で確認できるようにする。
- Backlog増加を道路の渋滞として表現し、障害と処理能力不足を区別する。
- スケールアウト時はビルが増え、スケールイン時は該当ビルを撤去または縮退表示する。
- 実行基盤と業務処理基盤の状態を切り替えて確認できるようにする。
- 実ネットワークの依存関係を取得していない道路は演出として扱う。

対象が増えた場合は全体の集計、異常優先表示、グループ内の詳細表示を組み合わせる。監視対象全件の状態は一覧から確認可能にし、描画数の制限によって障害を見落とさない設計とする。

## 7. 共通データ収集サービスへの発展

### 7.1 目標構成

```mermaid
flowchart TD
    N[Nomad API] --> C
    T[Temporal API] --> C
    K[Kubernetes API] --> C
    C[.NET 8 共通収集サービス]
    C --> A[正規化・判定・履歴]
    A --> D[CSV / JSON / HTTP]
    D --> R[SERVER RACER]
    D --> S[SERVER CITY]
    D --> F[DATA FLOW]
```

現在のWindows一体型アプリで使っている収集ロジックを、UI非依存の共通ライブラリとして分離する。その上でWindowsからもLinuxのバックグラウンドサービスからも呼び出せるようにする。

### 7.2 プロジェクト構成案（将来）

```text
ServerMonitor/
  src/
    Monitor.Core/             共通型・状態判定・設定
    Monitor.Collectors/       Nomad / Temporal / Kubernetes
    Monitor.Service/          .NET 8 常駐収集・HTTP配信
    Monitor.Desktop/          Windows + WebView2
  web/
    racer/                    SERVER RACER
    city/                     SERVER CITY
    data-flow/                DATA FLOW
  deploy/
    windows/                  起動・配布設定
    container/                Dockerfile、nginx設定
    kubernetes/               Deployment、Service、RBAC等
  tests/                      判定・収集・連携試験
  README.md
```

上記は提案する新構成。既存のWebView2プロジェクトをすぐに破棄せず、共通ライブラリを利用する形へ段階的に移行する。

### 7.3 共通データ形式（設計案）

既存のCSV形式との互換性を保ちながら、将来の複数ソース統合用にスキーマのバージョンを持たせる。

| 項目 | 意味 |
|---|---|
| schemaVersion | 共通スキーマのバージョン |
| time / lastSuccessAt | 観測時刻 / 最終正常取得時刻 |
| source | nomad / temporal / kubernetes |
| environment / cluster / namespace | 環境・クラスタ・名前空間 |
| entityType / entityId | 対象の種類と一意識別子 |
| group / displayName | グループと表示名 |
| state / reason | 判定状態と根拠 |
| freshness / sourceStatus | 鮮度と取得元の状態 |
| metrics | Backlog、再起動回数、CPU等の取得済み値 |
| relations | 他の監視対象との確認済みの対応関係 |

初期は既存CSVを維持し、複雑な関係や履歴はJSON形式も検討する。既存HTMLが新しい形式を読み込むための変換処理またはパーサーも追加する。

取得はソースごとに独立させ、あるAPIへの接続失敗が他のAPIの収集を止めないようにする。欠測値は空値または明示的な不明値として扱い、0で補完しない。保存は一時ファイルからの置き換え等で途中の書き込みが表示側に見えないようにする。

### 7.4 運用方式

| 方式 | 想定構成 |
|---|---|
| Windows一体型 | C#収集 + WebView2。現行の手軽な構成を維持 |
| Windows分離型 | C#バックグラウンドサービス + nginxまたはWebView2 |
| Linux / Docker | .NET 8収集コンテナ + nginx等 |
| Kubernetes | 収集サービスのDeployment + Service + Web配信 |

Kubernetes版ではWindows専用のWebView2をコンテナへ移植する必要はない。UI非依存の.NET収集処理と静的HTMLを別々に配信する。

- HTML・アセット・データAPIを適切なWebサーバーから配信する。既存ブラウザ版の同一オリジンの取得方式を維持できる構成を優先する。
- 秘密情報は接続設定と分離し、環境変数や適切なSecret管理で扱う。CSVやHTMLに含めない。
- 監視サービスの稼働状態と各APIの取得状態を独立して監視する。
- 必要に応じて永続ストレージ、履歴保存期間、ログローテーションを設定する。
- 複数インスタンスで同じファイルを更新する場合の競合を避ける。
- 業務上の内部名・Identity・イベント情報を含むため、認証・TLS・アクセス制限を設ける。

## 8. 実装ロードマップ

| フェーズ | 開発内容 | 完了条件 |
|---|---|---|
| 0 | 現行Temporal版のKubernetes環境への接続試験 | 実際のWorker検出数と状態が照合できる |
| 1 | Kubernetes API収集機能の追加 | Pod・Container・Deploymentの状態を取得し、RACER/CITYで表示できる |
| 2 | 共通型・ソース別収集処理・統合判定 | Nomad、Temporal、Kubernetesを同時収集し、障害の根拠とデータ鮮度を区別できる |
| 3 | 更新・縮退・スケールへの対応、可視化改善 | 意図した増減と実障害を区別でき、履歴や対象識別が維持される |
| 4 | .NET 8収集サービスの分離・コンテナ化 | Windows版を維持し、LinuxおよびKubernetes上で収集とWeb配信が可能になる |
| 5 | 共通基盤の運用強化・DATA FLOW連携 | 単一収集基盤から複数UIを更新し、履歴、認証、収集エラー監視を運用できる |

最初の着手はフェーズ0を推奨する。Kubernetes上のTemporal Worker監視だけで要件が満たされる場合は、追加開発なしで利用を開始できる可能性がある。

## 9. 受入試験の項目

| 試験 | 期待する結果 |
|---|---|
| 正常なWorkerを登録 | キュー・種別別の検出枠と表示が一致 |
| Workerを停止 | 更新遅延または連続未検出後に警告・障害。該当枠を保持 |
| Workerを再起動・再配置 | 新Identityを検出し、対応情報がある場合に枠を継続 |
| Workerゼロのキュー | 最低数未満を表示し、キューが監視対象から消えない |
| Backlogが増加・減少 | 演出とグラフが変化し、合計が重複加算されない |
| Podのクラッシュ | コンテナの理由・再起動数とTemporal側の状態を確認可能 |
| ローリング更新 | 設定した猶予・最低稼働数を反映し、意図しない全車障害を抑制 |
| スケールアウト・イン | 監視枠数・集計・車両またはビルが適切に更新 |
| APIの接続断・権限不足 | データ取得エラーとして通知し、前回値を保持。未検出回数を誤加算しない |
| 異なるAPIの部分障害 | 他の収集元は継続し、失敗した情報は古いと明示 |
| CSV更新・配信エラー | 途中の書き込みを取り込まず、復旧時に正常更新 |
| 正常・障害・復旧の切り替え | RACERが設定通りレースと監視・中継を切り替える |
| 多数の監視対象 | 描画負荷を制御しつつ全件集計と障害一覧を確認可能 |
| Windows / Linux / Kubernetes配布 | それぞれの動作環境で起動、設定変更、終了、再起動が正常 |

現行の `Test-TemporalFeed.ps1`、`Test-NomadFeed.ps1`、`Checks/Checks.csproj` を活用し、統合判定とKubernetesの模擬データ試験を追加する。最後は実環境で検証する。

## 10. 現行ソースとの対応

| ファイル | 役割・主な改修方針 |
|---|---|
| `WebView2/TemporalWorkerService.cs` | Temporal照会・CSV出力。将来の収集ライブラリへ分離 |
| `WebView2/TemporalMonitor.cs` | Worker追跡・判定。共通判定機能の基礎として活用 |
| `WebView2/NomadCore.cs` | Nomad API照会と状態分類 |
| `WebView2/NomadWorker.cs` | Nomadの収集・保存 |
| `WebView2/Settings.cs`、`targets.json` | 接続先、監視対象、しきい値の設定。複数ソース設定を追加予定 |
| `WebView2/Program.cs` | Windows UI、収集サービス起動、WebView2通知 |
| `src/app.js` | 画面表示・状態判定結果の描画・CSV連携 |
| `src/index.html` | 操作画面、集計、監視パネル |
| `assets/` | RACERの車両・背景素材。既存方式を維持 |
| `Build-HTML.bat` / `Build-HTML.ps1` | 単体HTMLへの生成 |
| `Run.bat` / `Publish.bat` | Windows開発・配布 |

RACERとCITYの収集処理を共通化することで、今後の監視元の追加を一度の改修で両アプリへ反映できる状態を目指す。既存のHTML単体運用、外部データ連携、Windows一体型の使い勝手は維持する。
