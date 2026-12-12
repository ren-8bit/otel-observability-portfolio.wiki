# 🏗️ Observabilityスタック概要 (Loki, Prometheus, Tempo)

このドキュメントは、本ポートフォリオで使用されている分散トレーシング、メトリクス、ロギング（オブザーバビリティ）の主要コンポーネントと、それぞれの設定ファイルに基づいた役割を説明します。

---

## 🧩 1. ロギングシステム (Loki)

Lokiは、ログデータの収集、保存、およびクエリを可能にするシステムです。シンプルな構造でラベルベースのフィルタリングを行うことが特徴です。

**💾 設定ファイル:** `observability/loki-config.yaml`  
**📜 主要な構成:**

*   **永続化 (Storage):** ファイルシステム (`filesystem`) にデータを保存します。
*   **データ収集 (Ingester):**
    *   チャンクの非アクティブ期間 (`chunk_idle_period`) は30分に設定されています。
    *   チャンクの目標サイズ (`chunk_target_size`) は1MBです。
*   **スキーマ (Schema):**
    *   Time Series Database (TSDB) を使用し、スキーマは`v13`が適用されています。
    *   インデックスは24時間ごとにリセットされるように設定されています。
*   **制限 (Limits):**
    *   ログの保持期間 (`retention_period`) は72時間に設定されています。

**💡 留意点:** ログデータの構造化メタデータ（`allow_structured_metadata`）の使用が許可されています。

---

## 📈 2. メトリクスシステム (Prometheus)

Prometheusは、各種サービスから公開されるメトリクスを収集・保存し、クエリするためのシステムです。

**⚙️ 設定ファイル:** `observability/prometheus.yml`
**🎯 スクレイピング対象ジョブ (Scrape Targets):**

この設定では、複数の異なるサービスからメトリクスを収集するジョブが定義されています。

1.  **`otel-collector` (OpenTelemetry Collector):**
    *   ターゲット: `otel-collector:8889`
    *   役割: OTel Collector自体からメトリクスを収集します。
2.  **`prometheus`:**
    *   ターゲット: `localhost:9090`
    *   役割: ローカルでのPrometheusインスタンス自体のメトリクス収集用です。
3.  **`envoy-sli` (Envoy Service Mesh):**
    *   ターゲット: `envoy:9901`
    *   収集するメトリクス: リクエストの成功/失敗、およびレイテンシ（`http_downstream_rq_*`, `cluster_upstream_rq_*`）など、トラフィックに関するメトリクスが主に取得されます。
4.  **`otel-collector-internal`:**
    *   ターゲット: `otel-collector:8888`
    *   収集するメトリクス: OTel Collectorの内部的な処理状況（受信、拒否されたスパン/ログ/メトリクス、エクスポートの成功/失敗など）を監視します。
5.  **`loki-sli`:**
    *   ターゲット: `loki:3100`
    *   収集するメトリクス: Lokiへのログ関連のレイテンシメトリクス。
6.  **`tempo-sli`:**
    *   ターゲット: `tempo:3200`
    *   収集するメトリクス: Tempoへのトレース関連のレイテンシメトリクス。

---

## 🧩 3. トレースシステム (Tempo)

Tempoは、分散トレーシングデータ（トレースID、スパン）を収集し、保存するためのシステムです。

**📄 設定ファイル:** `observability/tempo-config.yaml`
**📩 受信 (Receiver):**

*   **OTLP (OpenTelemetry Protocol):** gRPC経由で `0.0.0.0:4317` からトレースデータを受け付けます。

**<0xF0><0x9F><0x97><0x83>️ ストレージと処理 (Storage & Processing):**

*   **トレースデータ (Trace):** ローカルファイルシステム (`local`) にブロックを保存し、WAL（Write Ahead Log）を使用します。
*   **プロセッサ (Processor):**
    *   `service-graphs`: サービスの相互関係グラフ（Service Graph）の生成を目的として設定されています。
    *   `service_graphs`プロセスは、サービス名やDB名などの属性情報を用いてグラフを構築します。
*   **メトリクス生成 (Metrics Generator):**
    *   Tempoは、収集したトレースデータからメトリクスを生成する機能（`metrics_generator`）を使用しています。
    *   このメトリクスはPrometheusのAPIエンドポイントへリモート書き込み (`remote_write`) されます。

**🚀 統合的な流れ:**
システム全体の動きは、以下のフローでデータが収集されます。
`Application -> (OpenTelemetry SDK) -> OTel Collector -> (OTLP) -> Tempo (トレース) + Loki (ログ) + Prometheus (メトリクス)`
その後、収集されたメトリクスはPrometheusにより集約され、Grafanaなどのダッシュボードで可視化されます。

---
*本ドキュメントは、プロジェクト内のコード構造と仕様をCloudCode/Ollamaがまとめたものです。*
