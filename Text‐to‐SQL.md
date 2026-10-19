# 実践的 Text-to-SQL 導入・設計ガイド：MLB Statcast 分析基盤の実例

## 1. はじめに：Text-to-SQL とは？（非エンジニア向け解説）

### 1.1 Text-to-SQL とは何か？（一言でいうと）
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

データベースには膨大なデータが蓄積されていますが、通常は **「SQL（エスキューエル）」** という専門の問い合わせ言語を書かなければデータを取り出せません。  
Text-to-SQL は、人間とデータベースの間に入り、**「日常会話の質問から裏側で SQL を自動生成し、データを引き出してきてくれる」** 仕組みです。

### 1.2 これがあると何が嬉しいのか？（ビジネス・ユーザー視点のメリット）
1. **誰でもデータを使える（データの民主化）**:
   - SQL が書けない企画職・記者・マーケターでも、チャット感覚で自由にデータを集計・閲覧できます（エンジニアへの「データ抽出依頼チケット」が不要になります）。
2. **待ち時間がゼロになる（圧倒的なスピード）**:
   - 依頼してから数日待つ必要がなく、数秒〜十数秒で結果が返ってくるため、仮説検証のサイクルが即座に回ります。
3. **エンジニア・アナリストの負担軽減**:
   - 日常的な「ちょっとこの数字出して」という定型作業から解放され、本来の開発や分析業務に専念できます。
4. **【本実例】集計から「リッチな解説記事の執筆」まで全自動化**:
   - 数字を返すだけでなく、集計結果を別の執筆 AI に渡すことで、「データを読み解いたプロのような解説記事」をワンクリックで生成・公開できます。

### 1.3 従来の「検索・ダッシュボード」との違い

| 比較項目 | 固定のダッシュボード (BIツール) | Text-to-SQL (AI) |
| :--- | :--- | :--- |
| **見られるデータ** | あらかじめエンジニアが用意した画面・グラフのみ | **言葉で表現できるものなら何でもその場で動的に集計** |
| **新しい切り口** | 新しいグラフを追加するには画面改修が必要 | **プロンプトを変えるだけで即座に対応可能** |
| **操作の難易度** | 複雑なフィルターや絞り込み操作の学習が必要 | **日本語で質問文を入力するだけ** |
| **組み合わせ** | 決められた項目同士の比較に限られる | 「〇〇と△△を組み合わせて、□□な条件で集計して」が可能 |

---

## 2. Text-to-SQL 基盤は何を必要としているのか（システム構成）

Text-to-SQL は「LLM にプロンプトを投げて SQL を書かせる」だけでは実用的な精度や安全性を保てません。本リポジトリの実装では、以下の **4つのレイヤー** を整備しています。

```mermaid
flowchart TD
    subgraph KnowledgeLayer ["1. 知識・RAG層 (Qdrant / Vanna.aiパターン)"]
        DDL["テーブル定義 (DDL)"]
        DOC["ドメイン知識・業務ルール"]
        SQL["サンプルクエリ (Few-shot)"]
    end

    subgraph LLMLayer ["2. 推論・生成層 (Gemini / TextToSqlEngine)"]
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

### 2.1 コンポーネント一覧

| コンポーネント | 採用技術・位置づけ | 役割・選定理由 |
| :--- | :--- | :--- |
| **Text-to-SQL 基盤** | **Vanna.ai (設計思想)<br>＋ 独自実装 (`TextToSqlEngine`)** | **【アーキテクチャ】**<br>Text-to-SQL の標準 OSS である **Vanna.ai** の RAG パターン（DDL / ドキュメント / SQL サンプルの 3 要素ベクトル検索）をアーキテクチャの骨格として採用。<br>**【実行エンジン】**<br>本システムでは、ClickHouse 特有の型制約・FINAL 修飾子の注入や、Gemini の最新 SDK 連携、API 障害時のモデルフォールバック、`sqlparse` による破壊的クエリ排除を完全に制御するため、Vanna.ai の思想をベースに自前クラス（`TextToSqlEngine`）として実装。 |
| **ベクトル DB (RAG ナレッジストア)** | **Qdrant** (`qdrant/qdrant`) | DDL、指標解説ドキュメント、サンプル SQL のベクトル検索（Gemini 埋め込み 3072 次元） |
| **推論 / 埋め込み LLM** | **Google Gemini** (`gemini-3.8-flash` / `gemini-embedding-001`) | SQL 生成、ベクトル化、企画壁打ち、解説記事執筆 |
| **OLAP データストア** | **ClickHouse** | 大規模な投球・打球・試合データの高速集計 |
| **永続化 RDB** | **PostgreSQL** | 生成された記事、実行 SQL、メタデータの保存 |
| **フロントエンド** | **Next.js** (Fluent UI, react-markdown) | 対話型チャット画面、記事一覧・Markdown レンダリング |

> **他プロジェクトで実装を検討する場合の指針**:  
> 基本は **Vanna.ai**（Python ライブラリ `vanna`）をそのまま利用することで、手軽に RAG 型 Text-to-SQL を立ち上げられます。  
> 本リポジトリのように「自社 DB 特有の方言や制約が厳しい」「LLM の障害フォールバックを細かく制御したい」「安全ガードレールを強固にしたい」という段階になった際に、Vanna の 3 要素設計を保ったまま独自エンジンへ拡張するのがベストプラクティスです。

---

## 3. 知識データ（ベクトル DB に登録する 3 つのナレッジ）

Vanna.ai の設計に基づき、事前に Qdrant に学習させている 3 種類の知識です（`apps/article-generator/src/training_data.py`）。

```mermaid
graph TD
    subgraph Qdrant ["Qdrant ベクトル知識ベース"]
        DDL["① テーブル定義 (DDL)\nカラム名、データ型、テーブル構造"]
        DOC["② ドメイン知識 (Documentation)\n指標定義、集計ルール、テーブルの役割"]
        SQL["③ クエリ例 (SQL Examples)\n質問と正解SQLのペア (Few-shot)"]
    end
    
    Qdrant -->|ユーザーの質問で検索| Prompt["プロンプト合成 (LLMへ注入)"]
```

1. **テーブル定義 (DDL)**: ClickHouse から取得した実テーブルの `CREATE TABLE` スキーマ。
2. **ドメイン知識・業務ルール (Documentation)**:
   - 指標の定義（例: `launch_speed >= 95` が Hard Hit、`launch_speed_angle = 6` が Barrel など）。
   - テーブルのリレーションと各テーブルの使い分けルール。
3. **サンプルクエリ (Few-shot SQL Examples)**:
   - 「自然言語の問い」と「正解 ClickHouse SQL」のペア。集計パターンや CTE 結合の書き方を LLM に学習させます。

---

## 4. 実装で判明した重要課題・ハマりどころ（ドメイン & DB 制約）

汎用プロンプトでは解決できず、**プロンプトや学習ドキュメントに明示的な制約として組み込んだリアルな知見**です。

1. **型キャストの厳格性 (Type Strictness)**:
   - ClickHouse は JOIN ON 条件で符号の有無まで完全一致を求めます。
   - `statcast_raw` の `game_pk`, `batter`（Int64）と、他テーブルの `UInt64` を結合する際は、必ず `toUInt64(s.batter) = p.player_id` と明示的キャストを強制。
2. **重複排除と `FINAL` 修飾子 (ReplacingMergeTree)**:
   - 非同期マージ前は同一 ID の更新前後の行が残るため、結合時に `FINAL` 修飾子（`JOIN statcast.players p FINAL`）を付けないと、打席数や本塁打数が **2倍以上に増殖（ファンアウト）** します。
3. **適切な集計母数の指定（BBE: Batted Ball Events）**:
   - 平均打球初速やハードヒット率を集計する際、`s.launch_speed IS NOT NULL` だけだとファウル球まで含まれて数値が低く歪みます。必ずインプレー打球を表す `s.type = 'X'` の絞り込みを強制。
4. **シーズン成績の試合区分（`game_type`）**:
   - 年度の集計でオープン戦やポストシーズンが混入しないよう、`games` テーブルを結合して `g.season = YYYY AND g.game_type = 'R'`（レギュラーシーズン）で絞り込むルールを学習。
5. **テーブル粒度の不一致とファンアウト防止**:
   - `boxscore_batting`（1試合1行）と `statcast_raw`（1投球1行）を直接 JOIN すると、打席数が投球数分（約20倍）複製されます。両方の指標が必要な場合は、必ず CTE（`WITH ...`）で選手ごとに事前集約してから結合させるルールを徹底。
6. **SQL セキュリティガードレール**:
   - `sqlparse` で AST 解析を行い、セミコロンによる複数実行を遮断。`SELECT`/`WITH` 以外のクエリや、`DROP`/`ALTER`/`DELETE` 等の危険単語を排除。

---

## 5. Text-to-SQL はどのように動いているのか（動作フロー）

### 5.1 単一クエリの実行サイクル（`apps/article-generator/src/text_to_sql.py`）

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
    Note over Qdrant: DDL(上位3件), Doc(上位2件), SQL例(上位3件)を検索
    Qdrant-->>Engine: 関連メタデータ返却
    Engine->>Engine: プロンプト合成 (厳格ルール + RAGコンテキスト)
    Engine->>Gemini: generate_content(prompt) [フォールバック付]
    Gemini-->>Engine: 生成された SQL
    Engine->>Validator: validate_safe_sql(sql)
    alt 不正なSQL (SELECT/WITH以外、危険単語)
        Validator-->>Engine: Validation Error
        Engine-->>Caller: エラー結果返却
    else 検証通過
        Validator-->>Engine: OK
        Engine->>CH: run_query(sql)
        CH-->>Engine: 集計結果 (pandas DataFrame)
        Engine-->>Caller: 成功結果 (SQL, DataFrame, メタデータ)
    end
```

---

## 6. 発展形：単発の限界と「多段オーケストレーション」への進化（Issue #98）

### 6.1 なぜ「1プロンプト → 1SQL → 1記事」ではダメだったのか？
Issue #54 の初期実装では、1つのお題から 1 本の SQL を生成して記事を書かせましたが、以下の壁にぶつかりました。
- **問いや仮説の欠落**: 「3選手を比較して」と投げると、LLM は当たり障りのない平均スタッツ（打率・本塁打）の表を 1 個出すだけで、深掘りした考察ができない。
- **1本の SQL の限界**: 「基本スタッツ」「打球の質（初速・角度）」「球種別適応度」を 1 本の SQL で出そうとすると SQL が破綻する。

### 6.2 Text-to-SQL を「素材集めツール」へ再定義
Issue #98 では、Text-to-SQL を「完成原稿を書く主役」から**「編集部のお抱えデータアナリスト（素材集めツール）」**へと位置づけ直しました。

```mermaid
flowchart TD
    User([ユーザー / ライター]) <-->|対話・アイデア出し| Desk[1. 編集デスク AI\nArticleDeskAgent]
    
    Desk -->|企画書 & 取材指示リスト| Orchestrator[2. オーケストレーター\nMultiArticleService]
    
    subgraph Gathering ["3. 素材収集（Text-to-SQL を複数回呼び出し）"]
        Orchestrator -->|取材①: 基本打撃成績| Worker1[Text-to-SQL + ClickHouse]
        Orchestrator -->|取材②: 打球品質 Barrel%| Worker2[Text-to-SQL + ClickHouse]
        Orchestrator -->|取材③: 95mph+速球適応| Worker3[Text-to-SQL + ClickHouse]
    end
    
    Worker1 -->|素材① 表| Synthesizer[4. 執筆 AI\nMultiDataArticleSynthesizer]
    Worker2 -->|素材② 表| Synthesizer
    Worker3 -->|素材③ 表| Synthesizer
    
    Synthesizer -->|章立てされた完成記事| DB[(PostgreSQL / Web UI)]
```

1. **編集デスク AI（企画・壁打ち）**:
   - チャットで対話し、「パワー」「速球適応力」「打球方向」といった切り口を提案。章立てと、**章ごとに必要な「取材クエリリスト（Text-to-SQL への指示）」** を策定。
2. **素材集め（Text-to-SQL の複数回呼び出し）**:
   - 策定された指示に沿って Text-to-SQL を複数回実行し、確実なファクトデータ（表）を個別に集める。
3. **執筆 AI（記事合成）**:
   - 集まった複数の素材表を各章に埋め込みながら、ストーリー性のある立体的な総合解説記事を執筆。

---

## 7. まとめ・Text-to-SQL 導入チェックリスト

他システムで Text-to-SQL を導入する際に確認すべきチェックリストです。

- [ ] **1. アーキテクチャの選定**:
  - Vanna.ai のような RAG パターン（DDL / Doc / SQL例）を採用しているか？
- [ ] **2. 独自エンジンへの拡張要否**:
  - 対象 DB 固有の方言・型キャスト・重複排除のルールをプロンプトに注入できているか？
- [ ] **3. 安全性ガードレール**:
  - AST 構文解析（`sqlparse` 等）で `SELECT`/`WITH` 以外を遮断し、マルチステートメントを防いでいるか？
- [ ] **4. LLM の耐障害性**:
  - API 混雑時（503 等）のモデルフォールバック機構を用意しているか？
- [ ] **5. 多段オーケストレーションの視野**:
  - 1 つの SQL で全てを解決しようとせず、エージェントが複数回 SQL を呼んで素材を集められる構成になっているか？
