# 実践的Text-to-SQL導入・設計ガイド：MLB Statcast 分析基盤の実例

## はじめに：Text-to-SQL とは？

### 1. Text-to-SQL とは何か？（一言でいうと）

> **「普段使っている普通の言葉（日本語）を、データベースが理解できる専用言語（SQL）に自動翻訳してくれる AI 通訳機能」** です。

```
【人間の言葉（自然言語）】
「2026年の村上宗隆選手の本塁打数と平均打球初速を教えて」
             ↓
     🤖 [Text-to-SQL] （AI が自動翻訳）
             ↓
【データベースの言葉（SQL）】
SELECT countIf(events='home_run'), avg(launch_speed) FROM statcast_raw ...
             ↓
【集計結果】
「本塁打：35本、平均打球初速：86.4 mph」
```

#### なぜ「通訳」が必要なのか？
企業のデータベースには膨大なデータが眠っていますが、データベースは人間の日常会話（「昨日の売り上げ見せて」「大谷選手の打率出して」など）を理解できません。
データを引き出すには **「SQL（エスキューエル）」** というプログラミング言語のような専用の問い合わせ文を書く必要があります。

Text-to-SQL は、人間とデータベースの間に入り、**「人間が日常の言葉でお題を投げるだけで、裏側で勝手に SQL を組み立ててデータを取ってきてくれる」** 技術です。

---

### 2. これがあると「何が嬉しいのか？」（導入のメリット）

#### ① 専門知識がなくても、誰でも即座にデータを使える（データの民主化）
- **従来**: 「あのデータが見たい」と思ったら、SQL が書けるエンジニアやデータアナリストに「抽出依頼チケット」を出し、作業してもらうのを待つ必要がありました。
- **Text-to-SQL 導入後**: 企画担当者、記者、マーケターなど、**プログラミングができない人でもチャット感覚で自由にデータを検索・集計できる** ようになります。

#### ② 待ち時間がゼロになり、意思決定・検証のスピードが跳ね上がる
- **従来**: 依頼してからデータが届くまで半日〜数日かかり、「やっぱり別の切り口も見たい」となるとさらに数日かかっていました。
- **Text-to-SQL 導入後**: その場で思いついた疑問を投げれば、**数秒〜十数秒で結果が返ってくる** ため、仮説検証やアイデア出しのテンポが劇的に向上します。

#### ③ エンジニア・データアナリストの負担が大幅に減る
- 開発者やアナリストが日常的に追われがちな「ちょっと〇〇の数字を出してほしい」という定型的なデータ抽出作業から解放され、本来注力すべきシステム開発や高度な機械学習モデルの構築に専念できます。

#### ④ 【本プロジェクトの実例】「データ集計」から「考察記事の執筆」まで全自動化できる
- 単に「数字や表を画面に出す」だけで終わらず、集計された生データを別の執筆 AI に渡すことで、**「データを読み解いてプロのような視点で考察したリッチな解説記事」をワンクリックで自動作成・公開する** ところまで自動化できます。

---

### 3. 従来の「検索・ダッシュボード」と何が違うのか？

| 比較項目 | 固定のダッシュボード (BIツール) | Text-to-SQL (AI) |
| :--- | :--- | :--- |
| **見られるデータ** | あらかじめエンジニアが用意した画面・グラフのみ | **言葉で表現できるものなら何でもその場で動的に集計** |
| **新しい切り口** | 新しいグラフを追加するには画面改修が必要 | **プロンプトを変えるだけで即座に対応可能** |
| **操作の難易度** | 複雑なフィルターや絞り込み操作の学習が必要 | **日本語で質問文を入力するだけ** |
| **組み合わせ** | 決められた項目同士の比較に限られる | 「〇〇と△△を組み合わせて、□□な条件で集計して」が可能 |

---

## 1. 概要・背景

本ドキュメントは、本リポジトリにおいて自然言語から SQL を自動生成・集計し、データ解説記事を出力する仕組み（Text-to-SQL）を導入した 2 つの Issue を題材に、**「Text-to-SQL をプロダクションに導入するために何が必要で、どのように動作しているのか」** を整理した技術資料です。

- **Issue #54**: 自然言語指示からの SQL 動的生成・集計による LLM 解説記事生成および公開機能の実装
- **Issue #98**: 対話型 AI による企画立案と複数データ素材集計・記事執筆の多段オーケストレーション機能の実装

---

## 2. Text-to-SQL は何を必要としているのか（必要要件・構成要素）

Text-to-SQL は「LLM にプロンプトを投げて SQL を書かせる」だけでは実用的な精度や安全性を保てません。本リポジトリの実装では、以下の **5つのレイヤー** を整備しています。

```mermaid
flowchart TD
    subgraph KnowledgeLayer ["1. 知識・RAG層 (Qdrant)"]
        DDL["テーブル定義 (DDL)"]
        DOC["ドメイン知識・業務ルール"]
        SQL["サンプルクエリ (Few-shot)"]
    end

    subgraph LLMLayer ["2. 推論・生成層 (Gemini)"]
        Prompt["プロンプト合成 (厳格な制約付与)"]
        Fallback["モデルフォールバック機構"]
    end

    subgraph ValidationLayer ["3. 安全性・検証層 (sqlparse)"]
        Parser["AST構文解析"]
        RuleCheck["SELECT/WITHのみ許可\n危険キーワード除外"]
    end

    subgraph DBLayer ["4. データ実行層 (ClickHouse / OLAP)"]
        StrictCast["型キャスト (Int64 ↔ UInt64)"]
        FinalMod["ReplacingMergeTree 重複排除 (FINAL)"]
        Granularity["CTEによる粒度不一致ファンアウト防止"]
    end

    KnowledgeLayer --> LLMLayer
    LLMLayer --> ValidationLayer
    ValidationLayer --> DBLayer
```

### 2.1 インフラストラクチャ・コンポーネント

| コンポーネント | 採用技術 | 役割 |
| :--- | :--- | :--- |
| **推論 LLM** | Google Gemini (`gemini-3.8-flash` / `gemini-3.5-flash-lite`) | SQL 生成、企画壁打ち、記事執筆 |
| **ベクトル DB (RAG)** | Qdrant (`qdrant/qdrant`) | DDL、指標ドキュメント、サンプル SQL のベクトル検索 |
| **OLAP データストア** | ClickHouse (`clickhouse/clickhouse-server`) | 投球・打球・ボックススコアの大規模データ集計 |
| **永続化 RDB** | PostgreSQL (`postgres:16-alpine`) | 生成された記事、実行 SQL、メタデータの保存 |
| **フロントエンド** | Next.js (`apps/web`, Fluent UI, react-markdown) | 対話型チャット画面、記事一覧・詳細表示 |

---

### 2.2 知識データ（ベクトル DB に登録する 3 種類のナレッジ）

LLM に適切な SQL を書かせるため、事前に Qdrant に登録（学習）させるデータは 3 種類に分類されます（[training_data.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/training_data.py)）。

1. **テーブル定義 (DDL)**:
   - ClickHouse から直接取得した `CREATE TABLE` スキーマ（カラム名、型定義）。
2. **ドメイン知識・業務ルール (Documentation)**:
   - 指標の定義（例: `launch_speed` 95mph 以上が Hard Hit、打球角度 8〜32度が Sweet Spot、`launch_speed_angle = 6` が Barrel など）。
   - テーブルのリレーションと各テーブルの役割・責務。
3. **サンプルクエリ (Few-shot SQL Examples)**:
   - 「質問文」と「正解の ClickHouse SQL」のペア。
   - よく使われる集計パターン（ランキング、年度絞り込み、相関分析、CTE 結合など）。

---

### 2.3 DB・ドメイン特有の制約と事前知識（実装で発覚した重要ハマりどころ）

汎用的な SQL プロンプトでは解決できず、**プロンプトやドキュメントに明示的にルールとして組み込む必要があった知見**です。

1. **型キャストの厳格性 (Type Strictness)**:
   - ClickHouse の JOIN ON 条件では、両辺の型（符号あり/なし）が完全に一致していなければエラーになります。
   - `statcast.statcast_raw` の `game_pk`, `batter`, `pitcher` は `Int64`。
   - `statcast.players.player_id`, `statcast.games.game_pk` は `UInt64`。
   - **対策**: `JOIN statcast.players p ON toUInt64(s.batter) = p.player_id` のように明示的キャストを必須化。
2. **重複排除と `FINAL` 修飾子 (ReplacingMergeTree)**:
   - `players`, `games`, `boxscore_*` は `ReplacingMergeTree` を採用しており、非同期マージ前は更新前後の同一 ID 行が複数存在します。
   - **対策**: JOIN 時や FROM 句で必ず `FINAL` 修飾子（`JOIN statcast.players p FINAL`）を付与。怠ると打席数や本塁打数が 2 倍以上に増殖（ファンアウト）します。
3. **試合区分（`game_type`）とシーズン集計**:
   - `statcast_raw.game_year = 2026` だけで絞り込むと、オープン戦（スプリングトレーニング）やポストシーズンが混ざり、公式記録と乖離します。
   - **対策**: `statcast.games` を結合し、`g.season = 2026 AND g.game_type = 'R'`（レギュラーシーズン）で絞り込むルールを学習。
4. **打球品質指標の集計母数（BBE: Batted Ball Events）**:
   - 平均打球初速やハードヒット率を集計する際、単に `launch_speed IS NOT NULL` で集計するとファウル球（`type = 'S'` や `'B'`）まで母数に含まれ、数値が過小評価されます。
   - **対策**: インプレー打球を表す `s.type = 'X' AND s.launch_speed IS NOT NULL` を必須母数として指示。
5. **テーブル粒度の混在によるファンアウト防止 (Granularity Fan-out Prevention)**:
   - `boxscore_batting`: 「1選手・1試合あたり 1 行」の集約テーブル。
   - `statcast_raw`: 「1投球あたり 1 行」の生データ（1試合で約 15〜25 行）。
   - **対策**: 両者を直接 JOIN すると打席数や安打数が約 20 倍に爆発します。両方の指標が必要な場合は、CTE（`WITH batting_stats AS (...), statcast_metrics AS (...)`）で選手ごとに GROUP BY してから外部で JOIN させるルールを徹底。
6. **適切なテーブル選択の強制**:
   - 選手の個人打撃成績（打率、OPS 等）を求める際に `boxscore_teams` や `boxscore_positions` を参照しないよう、テーブルの責務を明記。

---

### 2.4 セキュリティ・バリデーション層

LLM が生成した SQL をそのままデータベースで実行するのは極めて危険です（[clickhouse_client.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/clickhouse_client.py)）。

- **構文解析 (`sqlparse`)**:
  - トークン単位でパースし、セミコロンによる複数文実行（マルチステートメント）を遮断。
  - クエリの先頭が `SELECT` または `WITH`（CTE）以外で始まるものを即座に拒絶。
- **危険キーワードのブラックリスト除外**:
  - `DROP`, `TRUNCATE`, `ALTER`, `DELETE`, `UPDATE`, `INSERT`, `CREATE`, `RENAME`, `GRANT`, `SYSTEM`, `KILL`, `OPTIMIZE` 等が含まれていないか全トークンを走査。

---

### 2.5 耐障害性とモデルフォールバック

- 外部 LLM API のスパイク・503 エラー（一時的な混雑）に備え、優先モデル（`gemini-3.8-flash` 等）が失敗した際に自動で別モデル（`gemini-3.5-flash-lite`, `gemini-3.1-flash-lite` 等）へ切り替えるフォールバックチェーンを実装。

---

## 3. Text-to-SQL はどのように動いているのか（動作フロー）

### 3.1 単一クエリの実行サイクル（[text_to_sql.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/text_to_sql.py)）

ユーザーまたはエージェントから 1 つの自然言語の問いが渡された際の詳細フローです。

```mermaid
sequenceDiagram
    autonumber
    actor Caller as 呼出元 (CLI / エージェント)
    participant Engine as TextToSqlEngine
    participant Qdrant as Qdrant (Vector DB)
    participant Gemini as Google Gemini
    participant Validator as 安全性バリデータ (sqlparse)
    participant CH as ClickHouse

    Caller->>Engine: process("2024年のチーム別本塁打数ランキング")
    Engine->>Qdrant: retrieve_context(query)
    Note over Qdrant: DDL(上位3件), Doc(上位2件), SQL例(上位3件)を類似度検索
    Qdrant-->>Engine: 関連メタデータ (Payload)
    Engine->>Engine: プロンプト合成 (厳格な制約 + RAGコンテキスト)
    Engine->>Gemini: generate_content(prompt) [フォールバック付]
    Gemini-->>Engine: 生成されたSQL文字列 (Markdown除去)
    Engine->>Validator: validate_safe_sql(sql)
    alt 安全性違反 (SELECT/WITH以外、危険単語)
        Validator-->>Engine: Validation Error
        Engine-->>Caller: エラー結果返却
    else 検証通過
        Validator-->>Engine: OK
        Engine->>CH: run_query(sql)
        CH-->>Engine: 集計結果 (pandas DataFrame)
        Engine-->>Caller: TextToSqlResult (SQL, DataFrame, 実行メタデータ)
    end
```

---

## 4. 単発 Text-to-SQL の限界と課題（Issue #54 での検証から見えたこと）

Issue #54 の初期導入では **「1プロンプト → 1本のSQL → 1本の記事執筆」** という一発変換モデルを採用しました。
単一選手の成績まとめ（例:「村上宗隆の2026年打撃スタッツ」）では機能したものの、複数選手や深い分析（例:「鈴木誠也・村上宗隆・岡本和真の比較レポート」）を試みた際に以下の致命的なボトルネックが浮き彫りになりました。

1. **「問い（仮説・ストーリー）」の欠落**:
   - 読ませるデータコラムには「なぜこの選手を比べるのか」「何が焦点なのか」という仮説が必要です。いきなり「3人を比較して」と指示すると、LLM は当たり障りのない `AVG, HR, RBI` 等の平均値テーブルを 1 本出力するだけになってしまいます。
2. **1本の SQL で表現できる情報密度の限界**:
   - 「基礎指標」「打球速度や角度（Barrel）」「対速球（95mph+）への適応度」「引っ張り/広角の打球方向」を 1 本の SQL で同時に出そうとすると、SQL が長大・複雑になりすぎるか、集計粒度（投球単位 vs 試合単位）が崩れてしまいます。
3. **データ集計とライティングの責務混同**:
   - 1 つの LLM 呼び出しで「複雑なデータ読み取り」と「面白い記事構成の作成」を同時に行わせると、LLM は安全運転（無難な数字の要約）に終始してしまいます。

---

## 5. 発展形：多段オーケストレーションへの進化（Issue #98）

Issue #98 では、Text-to-SQL の役割を「完成原稿を書く主役」から**「編集部のお抱えデータアナリスト（素材集めツール）」**へと再定義しました。

```mermaid
flowchart TD
    User([ユーザー / ライター]) <-->|対話・アイデア出し| Desk[1. 編集デスク AI\nArticleDeskAgent]
    
    Desk -->|企画書ドラフト & 取材指示リスト| Orchestrator[2. オーケストレーター\nMultiArticleService]
    
    subgraph Gathering ["3. 素材収集（Text-to-SQL エンジン）"]
        Orchestrator -->|取材①: 基本スタッツ| Worker1[Text-to-SQL + ClickHouse]
        Orchestrator -->|取材②: 打球品質| Worker2[Text-to-SQL + ClickHouse]
        Orchestrator -->|取材③: 剛速球適応| Worker3[Text-to-SQL + ClickHouse]
    end
    
    Worker1 -->|素材① DataFrame| Synthesizer[4. 執筆 AI\nMultiDataArticleSynthesizer]
    Worker2 -->|素材② DataFrame| Synthesizer
    Worker3 -->|素材③ DataFrame| Synthesizer
    
    Synthesizer -->|章立てされた完成記事| DB[(PostgreSQL / Web UI)]
```

### 5.1 役割分担の分離

1. **編集デスク AI（[article_desk_agent.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/article_desk_agent.py)）**:
   - ユーザーとチャット形式で壁打ちし、テーマの切り口（例:「パワー」「速球適応力」「打球方向」）を提案。
   - 記事タイトル、全体テーマ、各章のアウトラインとともに、**章ごとに必要な「取材項目（Text-to-SQL への自然言語クエリ）」** を構造化 JSON で出力。
2. **素材集めエージェント（[multi_article_service.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/multi_article_service.py)）**:
   - 策定された取材リストに沿って、**Text-to-SQL エンジンを複数回呼び出す**。
   - それぞれ独立した SQL を生成・検証・実行し、複数の「データ素材（DataFrame / 表）」を確実に収集。
3. **ライター AI（[multi_article_synthesizer.py](file:///d:/git/langgraph-statcast-agent/apps/article-generator/src/multi_article_synthesizer.py)）**:
   - 集まった複数のファクト表と企画アウトラインを受け取り、各章に対応する表を Markdown テーブルとして埋め込みながら、ストーリー性のある本格的な解説記事を合成。

### 5.2 実例（ドジャース vs ヤンキースの比較分析）での動き

- **企画**: 『東西名門決戦：ドジャース vs ヤンキースの得点力と長打力徹底比較』
- **発行された 2 つの Text-to-SQL 取材**:
  - **素材①（チーム得点力）**: ドジャースとヤンキースの総得点と総安打数を集計
    → `SELECT team_name, sum(runs), sum(hits) FROM boxscore_teams ...`
  - **素材②（長打力とOPS）**: 両チームの総本塁打数と平均OPSを集計
    → `SELECT team_name, sum(home_runs), avg(ops) FROM boxscore_teams ...`
- **成果**:
  - 1 本の無理な SQL にまとめず、2 つの明確な素材表として取得。
  - ライター AI が「安打数で勝るドジャースのつなぎの打撃」と「本塁打で勝るヤンキースの一発攻勢」という対比構造を鮮明に解説した記事を自動生成。

---

## 6. まとめ・導入チェックリスト

Text-to-SQL を自社システムや分析基盤に組み込む際に必要な要素のチェックリストです。

- [ ] **1. スキーマとドメインナレッジの RAG 化**
  - 単なる DDL だけでなく、「指標の定義」「テーブル間の関係」「よくある集計例（Few-shot）」をベクトル DB に格納しているか？
- [ ] **2. DB エンジン特有の癖・制約のプロンプト注入**
  - 型キャストの厳格さ、重複排除（`FINAL` 修飾子）、インデックスやパーティションの考慮が指示に含まれているか？
- [ ] **3. ドメイン集計の前提条件の標準化**
  - 公式スタッツに合わせるための絞り込み条件（レギュラーシーズン限定、打球母数の定義等）が定義されているか？
- [ ] **4. 厳格なセキュリティバリデーション**
  - AST パースによるマルチステートメント遮断、`SELECT`/`WITH` 以外のキーワード拒否を行っているか？
- [ ] **5. モデルの耐障害性**
  - API のスパイクや障害に備えたフォールバックモデルが設定されているか？
- [ ] **6. 単一 SQL に依存しない設計（多段オーケストレーション）**
  - 「1 つの問いで何でも解決しようとしない」設計になっているか？
  - 必要に応じて複数回 Text-to-SQL を呼び出し、素材を集めてから合成するパイプラインになっているか？
