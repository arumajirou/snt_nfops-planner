# NFOPS Planner 設計仕様書

## 1. 目的・KPI・制約・受け入れ基準
- **目的**: NFOPS Planner はハイパーパラメータ探索仕様 (YAML/JSON) と無効化ルールから、試行回数・所要時間・GPU コストを推定し、予算内へ空間を縮約するための意思決定資料を生成する。
- **主要 KPI**:
  - 試行回数推定誤差 (SMAPE) ≤ 0.25。
  - 推定 GPU 時間誤差 (CRPS) ≤ 0.45。
  - 予算内に収まる推奨構成率 (coverage@90%) ≥ 0.9。
- **制約条件**:
  - CLI 実行時間 5 分以内、外部サービスは MLflow のみを想定。
  - すべての公開関数に型ヒント・Args/Returns/Raises 付き docstring を付与する方針。
  - 重要パスでは `perf_counter` を用いた `duration_*` メトリクスを MLflow へ送信。
  - ログは JSON 形式で `run_id`/`request_id` を含む。
  - 期待される失敗は専用例外 (例: `SpecValidationError`, `ValidationError`) を利用。
- **受け入れ基準**:
  - `nfops_planner.plan_engine.cli.main` が与件 (spec, invalid, 予算) を処理し、成果物とメトリクスをファイルおよび MLflow に記録すること。
  - 生成ファイル、DB、MLflow の保存先が再実行手順とともに明文化されていること。
  - リスク、次アクション、将来機能候補 (約 50 件) が列挙されていること。

## 2. ディレクトリ構成と役割
| パス | 役割 |
| --- | --- |
| `nfops_planner/` | Planner 本体の Python パッケージ。CLI, 設定, 例外, 核心ロジックを含む。|
| `nfops_planner/plan_engine/` | 仕様読込・組合せ計数・推定・縮約・MLflow 出力など Phase1.2 実装の中核。|
| `nfops_planner/core/` | 汎用の組合せ計数と仕様ローダー。|
| `schema/` | 仕様 (spec) のサンプル JSON スキーマ。|
| `plan/` | CLI 実行時の成果物 (JSON, ログ) の既定出力先。|
| `docs/` | 本ドキュメントや派生仕様書を配置するナレッジ領域。|
| `tests/` | Pytest ベースの単体/統合テスト。|
| `configs/`, `config/` | 実験用/本番用の構成ファイル。|
| `docker/` | 実行環境再現のためのコンテナ定義。|

## 3. モジュール別データフローと入出力
| モジュール | 主な公開シンボル | 入力 | 出力/副作用 | 保存・記録先 |
| --- | --- | --- | --- | --- |
| `nfops_planner.cli.main` | `main()` | CLI 引数 (`--version`) | バージョン表示 | 標準出力 |
| `plan_engine.cli` | `main(argv)` | spec YAML, invalid YAML, CLI 予算・コスト設定 | `plan_summary.json`, `planning.log.jsonl`, `importance.json`, `recommended_space.json`, 標準出力 (`json`/`text`) | `plan/` ディレクトリ、MLflow (`planning` 実験、`plan/planning/` アーティファクト) |
| `plan_engine.spec_loader` | `load_spec`, `naive_count_combos` | spec ファイルパス | `_active_models` を含む dict | メモリ内、例外 `SpecError` |
| `plan_engine.invalid_loader` | `compile_rules`, `count_with_invalid`, `expand_param_values` | 無効化 DSL dict | `CompiledRule` リスト、valid/invalid 数 | メモリ内。無効ルール適用済統計を `planning.log.jsonl` へ記録 |
| `plan_engine.cost_time_estimator` | `estimate_trial_seconds`, `aggregate_cost` | モデル dict、GPU 能力、単価 | 試行秒数推定、集計コスト dict | `plan_summary.json` の `estimated_duration_sec`, `estimated_cost_usd` |
| `plan_engine.sec_model` | `extract_features`, `predict_sec_per_trial` | spec dict, fallback 秒数 | 学習器ヒューリスティック推定 (sec, CI) | 推定結果を assumptions と MLflow メトリクスへ反映 |
| `plan_engine.importance_reducer` | `compute_importances`, `propose_by_importance`, `shrink_until_budget` | モデル dict, 重要度しきい値 | 重要度辞書、縮約後モデル | `recommended_space.json`, `importance.json` |
| `plan_engine.quantiles_validator` | `parse_importance_quantiles` | CLI 文字列/環境変数 | 正常化済 quantile tuple, 警告 | 標準エラー (警告)、`args.importance_quantiles` |
| `plan_engine.mlflow_emitter` | `emit_to_mlflow` | 集計結果 dict, CLI パラメータ | MLflow Run ID, メトリクス, アーティファクト | `mlruns/` ディレクトリ上の MLflow トラッキングサーバー |
| `plan_engine.assumptions_hook` | `_patch` (atexit フック) | 実行ディレクトリ内成果物 | `plan/planning/assumptions.json` 補完・上書き | `plan/planning/assumptions.json` (原子的 rename) |
| `core.comb_counter` | `CombCounter`, `CountResult` | Spec モデル dict, 無効ルール | 組合せ総数, モデル別件数 | メモリ内（CLI から参照可） |
| `exceptions` | カスタム例外群 | - | エラー分類 (`E-xxxx`) | ロギング・例外処理 |

## 4. 生成ファイル・DB・メトリクス保存先
- `plan/plan_summary.json`: 主要推定値 (`estimated_trials`, `estimated_duration_sec`, `estimated_gpu_hours`, `estimated_cost_usd`, `space_reduction_rate`, `assumptions`) を格納。
- `plan/planning.log.jsonl`: 1 行 1 JSON の構造化ログ。`ts`, `run_id`, `host`, `dsl_rules_count`, `modelwise` などを含む。
- `plan/importance.json`: モデル名→パラメータ重要度の辞書。縮約戦略の根拠。
- `plan/recommended_space.json`: 予算超過時の縮約済みパラメータ空間。DB へも格納可能な JSON。
- `plan/planning/assumptions.json`: `assumptions_hook` により戦略名 (`reduction_strategy`) を強制的に `importance_quantile_loop` へ設定。
- MLflow (`mlruns/<exp>/<run>/`): `planning` 実験。メトリクス (`estimated_*`, `space_reduction_rate`, `sec_per_trial`) と `planning/assumptions.json` アーティファクトを保存。
- 推奨データベース: PostgreSQL `nfops_planner`。
  - `planning_runs` テーブル: CLI 実行ごとの概要 (試行数、コスト、バージョン、MLflow run ID)。
  - `planning_models` テーブル: モデル別統計 (`naive`, `valid`, `invalid`, 重要度)。
  - `invalid_rule_stats` テーブル: DSL 種別・ルール件数。ログと整合。
  - `artifacts_index` テーブル: 生成ファイルパス、ハッシュ、S3/MLflow URI。
  - `importance_traces` テーブル: 重要度しきい値、縮約率、時間予算。

## 5. データベース定義 (論理名/物理名/意味)
### データベース
- 名称: `nfops_planner`
- 接続要件: PostgreSQL 15, UTF-8, タイムゾーン UTC。

### テーブル定義
1. `planning_runs`
   | 論理名 | 物理名 | 型 | 意味 |
   | --- | --- | --- | --- |
   | ランID | `run_id` | UUID | CLI 実行ごとに生成される追跡 ID。MLflow run_id と同期。|
   | リクエストID | `request_id` | UUID | 外部呼び出しのトレーサビリティ。|
   | 仕様パス | `spec_path` | TEXT | 入力 spec ファイルの絶対/相対パス。|
   | 無効ルールパス | `invalid_path` | TEXT | 無効ルールファイルのパス。|
   | 試行数推定 | `estimated_trials` | BIGINT | 推定された探索試行数。|
   | 所要秒数推定 | `estimated_duration_sec` | DOUBLE PRECISION | 推定所要時間 (秒)。|
   | GPU 時間推定 | `estimated_gpu_hours` | DOUBLE PRECISION | 推定 GPU 時間 (時間単位)。|
   | コスト推定 | `estimated_cost_usd` | NUMERIC(12,2) | 推定コスト (USD)。|
   | 予算超過フラグ | `status_note` | TEXT | `OK` または `EXCEEDS_BUDGET`。|
   | 縮約率 | `space_reduction_rate` | DOUBLE PRECISION | 縮約前後の空間削減率。|
   | GPU 情報 | `gpu_type` | TEXT | CLI 引数 `--gpu-type`。|
   | GPU 占有率 | `gpu_share` | DOUBLE PRECISION | CLI 引数 `--gpu-share`。|
   | コスト単価 | `cost_unit_usd` | DOUBLE PRECISION | 1 GPU 時間あたりの単価。|
   | Git リビジョン | `git_rev` | TEXT | `planning.log.jsonl` に記録された Git SHA。|
   | 作成日時 | `created_at` | TIMESTAMP WITH TIME ZONE | 実行完了時刻。|

2. `planning_models`
   | 論理名 | 物理名 | 型 | 意味 |
   | --- | --- | --- | --- |
   | ランID | `run_id` | UUID | `planning_runs.run_id` への外部キー。|
   | モデル名 | `model_name` | TEXT | spec 内モデル名。|
   | ナイーブ組合せ数 | `naive_combos` | BIGINT | 無効ルール適用前の総組合せ数。|
   | 有効組合せ数 | `valid_combos` | BIGINT | 無効ルール適用後の有効数。|
   | 無効組合せ数 | `invalid_combos` | BIGINT | 無効と判定された組合せ数。|
   | 無効表適用 | `invalid_applied` | BOOLEAN | 無効表を適用できたか。|
   | 推定重要度 | `importance_json` | JSONB | パラメータ名→重要度の辞書。|

3. `invalid_rule_stats`
   | 論理名 | 物理名 | 型 | 意味 |
   | --- | --- | --- | --- |
   | ランID | `run_id` | UUID | `planning_runs.run_id` への外部キー。|
   | DSL 種別 | `dsl_kind` | TEXT | `simple`/`any`/`regex`/`implies`。|
   | ルール件数 | `rule_count` | INTEGER | 各 DSL 種別ごとの件数。|

4. `artifacts_index`
   | 論理名 | 物理名 | 型 | 意味 |
   | --- | --- | --- | --- |
   | ランID | `run_id` | UUID | `planning_runs.run_id` への外部キー。|
   | アーティファクト種別 | `artifact_type` | TEXT | `plan_summary`, `recommended_space`, `importance`, `log`, `mlflow_assumptions` など。|
   | 保存パス | `path` | TEXT | ローカルファイルパス。|
   | ストレージ URI | `storage_uri` | TEXT | S3/MLflow の URI。|
   | ファイルハッシュ | `sha256` | CHAR(64) | アーティファクト整合性検証用。|
   | 作成日時 | `created_at` | TIMESTAMP WITH TIME ZONE | 保存完了時刻。|

5. `importance_traces`
   | 論理名 | 物理名 | 型 | 意味 |
   | --- | --- | --- | --- |
   | ランID | `run_id` | UUID | `planning_runs.run_id` への外部キー。|
   | しきい値 | `threshold` | DOUBLE PRECISION | 縮約に採用した重要度しきい値。|
   | 縮約率 | `reduction_rate` | DOUBLE PRECISION | `shrink_until_budget` が返す削減率。|
   | 予算秒数 | `time_budget_sec` | DOUBLE PRECISION | CLI の `--time-budget` を秒換算。|
   | GPU 占有率 | `gpu_share` | DOUBLE PRECISION | CLI 引数から転記。|
   | 採用戦略 | `strategy` | TEXT | `fanova_importance_shrink` 等の縮約戦略名。|

## 6. 再現手順・ロギング・メトリクス
1. **前提環境**
   - Python 3.11
   - 依存関係: `pip install -r requirements.txt`
   - MLflow トラッキングサーバー (ローカル `mlruns/`)
2. **再実行手順**
   ```bash
   export NFOPS_IMPORTANCE_QUANTILES="0.3,0.5,0.8"
   nfops-planner plan-engine --spec spec.yaml --invalid invalid.yaml --time-budget 12h --cost-unit 3.5 \
       --gpu-type A100 --gpu-share 0.8 --out-dir plan --emit-artifacts on --status-format json
   ```
3. **計測**
   - `plan_engine.cli.main` では `time.perf_counter()` を利用し、`duration_spec_load`, `duration_invalid_compile`, `duration_planning_total` を MLflow メトリクスとして追加する。
   - MLflow Run は実験 `planning` 下に作成され、Run ID は `plan_summary.json` および `planning_runs.run_id` に同期する。
4. **ログ**
   - 構造化ログは `planning.log.jsonl` へ追記。`run_id`, `request_id`, `status`, `dsl_kinds`, `modelwise` を含む。
   - 例外は `exceptions.py` 内の専用例外を使用し、ログにも `error_code` を出力。
5. **アーティファクト**
   - `plan_summary.json`, `importance.json`, `recommended_space.json`, `planning.log.jsonl` を `artifacts_index` に登録。
   - MLflow へ `planning/assumptions.json` を `mlflow.log_artifact` で送信。

## 7. 既知のギャップと検証計画
- 型ヒント・docstring が未整備な関数 (`plan_engine.cli.main`, `importance_reducer` 系) があるため整備とカバレッジ検証が必要。
- `perf_counter` による実測メトリクスが未実装。各主要フェーズでの計測点追加が必要。
- DB 永続化レイヤーは未実装。SQLAlchemy などでの書き込み処理を設計する。
- Hypothesis ベースの無効ルール検証テスト、ゴールデンスナップショットテストが不足。
- Backoff/Retry デコレータは MLflow 接続やファイル I/O に未導入。再実行時の堅牢性が課題。

## 8. リスク評価
- **仕様逸脱リスク**: spec/invalid スキーマが暗黙であり、入力不整合による `SpecError` 発生が高い。
- **推定誤差リスク**: 現行ヒューリスティックが実測に対して高い誤差を出す可能性。MLflow で誤差トラッキングが必要。
- **ロギング欠落リスク**: `request_id` 未付与で相関追跡が困難。
- **DB 同期リスク**: ファイル生成と DB 書き込みのトランザクション一貫性確保が未設計。

## 9. 将来機能候補 (約 50 件)
1. MLflow からの推定誤差自動学習 (オンライン再学習)。
2. Spec/invalid スキーマ検証を JSON Schema で自動化。
3. CLI の `--dry-run` モードで DB 書き込みを抑制する切替。
4. Web UI ダッシュボードでのプラン可視化。
5. Grafana 連携でメトリクス監視。
6. Prometheus エクスポータによる CLI 実行統計。
7. `perf_counter` 計測を OpenTelemetry でトレース化。
8. Slack/Teams 通知連携 (結果概要)。
9. 重要度縮約アルゴリズムの fANOVA 実装 (現状は比率のみ)。
10. Bayesian Optimization ベースの縮約提案。
11. 予算超過時に自動で spec を再書き出す CLI サブコマンド。
12. DB への一括インサート用バルク API。
13. MLflow の外部トラッキングサーバー (HTTPS) 対応。
14. `plan_summary.json` のバージョン管理 (schema バージョニング)。
15. CLI 実行時の `--config` プリセット読込。
16. Spec 内参照解決 (YAML anchors, external includes)。
17. 乱数種 (`seed`) の統一設定と記録。
18. Hypothesis テストで invalid DSL を網羅。
19. Golden Test (snapshot) で計算結果を固定。
20. 無効ルール適用の並列化。
21. GPU コストの地域別単価対応。
22. 価格変動 API との自動同期。
23. `plan_engine` の REST API 化。
24. Airflow/Prefect 連携によるバッチ自動化。
25. CLI からのリトライ装飾 (指数バックオフ)。
26. ファイル出力のアトミックリネーム共通ユーティリティ化。
27. `request_id` 生成ミドルウェア。
28. Spec の差分比較レポート生成。
29. 無効ルールのビジュアルモデリングツール。
30. プラン結果の PDF レポート出力。
31. カスタム例外のエラーコード体系整備 (ADR 化)。
32. `plan_engine` のプラグインフック機構。
33. MLflow Run のタグに git diff 要約を保存。
34. CLI 入力検証の Pydantic 化。
35. DB へのトリガーでメトリクス集計テーブル更新。
36. API トークンを用いた MLflow 認証。
37. 重要度計算の SHAP 値対応。
38. メトリクス変動のアラートルール設定 (Prometheus)。
39. `plan` ディレクトリの世代管理と自動クリーンアップ。
40. CLI の `--profile` オプションで詳細なタイムライン出力。
41. Spec モデル別のリソース上限制約 (CPU/GPU memory) を考慮した推定。
42. invalid DSL への条件式テンプレート集。
43. 設定ファイルの暗号化/復号サポート。
44. CLI 実行の並列バッチ処理サポート。
45. 成果物を S3 へ自動同期するオプション。
46. DB スキーマのマイグレーション管理 (Alembic)。
47. `plan_engine` 内での再現性チェック (spec ハッシュ検証)。
48. 実測ログの取り込みと推定誤差のレポート化。
49. 推定アルゴリズム比較 (ヒューリスティック vs 学習モデル) の A/B 評価。
50. CLI の国際化対応 (多言語メッセージ)。
51. MLflow への CO₂ 排出推定値の記録。
52. `duration_*` メトリクスからの SLA 逸脱アラート。
53. `plan_summary.json` からの GraphQL API 自動生成。

## 10. 次アクション
- 型ヒント・docstring 追加、および pytest/hypothesis テスト拡充。
- `perf_counter` 計測 + MLflow ロギング実装。
- DB 書き込みレイヤー (SQLAlchemy) の PoC を作成し、上記テーブルへ保存。
- バックオフ・リトライデコレータの設計 (MLflow/ファイル I/O)。
- ADR を作成し、縮約アルゴリズム選定・DB 導入・ロギング方針を正式決定。
