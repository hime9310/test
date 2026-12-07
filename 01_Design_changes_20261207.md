# 01_Design.md の差し替え箇所(2026-12-07)

対象はリポジトリにある今の 01_Design.md。下の 5 か所だけを差し替える。ほかの章、目次、表は変えない。

---

## 1. 「1. 目的と範囲」 本文をまるごと差し替え

```markdown
## 1. 目的と範囲

現在のアーキテクチャレビュー業務は BP への依存が大きく、コストがかかっている。この依存とコストを減らすため、レビューの各工程をエージェントで行えるようにした。

範囲は、構成図の Mermaid 化からクローズまで(4.1)。出力はすべて案で、確定・利用者への連絡・ナレッジへの登録は人が行う。
```

---

## 2. 「2.1 構成図」 mermaid ブロックを差し替え

図の下の「色は役割を表す。…」の行はそのまま使える(色の割り当ては同じ)。

上から 人 → エージェント → ツールとフロー → Microsoft 365 の 4 段に並べ、線が交わらないようにした。線は直線。

````markdown
```mermaid
flowchart TB
  Eng["CMS Eng"]
  subgraph agent["DTG_Architecture_Review_Agent"]
    Orch["オーケストレーター"]
    Inst["指示文<br/>指示語の対応表・出力の形・厳守事項"]
    Sk["スキル 9本<br/>SKILL.md + Python"]
    Box["サンドボックス<br/>Python の実行場所"]
    Tools["コネクタ ツール 12本"]
    Flows["エージェント フロー 4本"]
  end
  subgraph m365["Microsoft 365"]
    Ref[("参照データフォルダ")]
    Case[("案件フォルダ")]
    Teams["Teams スレッド"]
    List[("案件状態 List")]
    Send[("送付用フォルダ")]
  end
  Eng <-->|"指示語 + RITM番号 + 画像 / 成果物 + 次の操作"| Orch
  Orch -->|毎回読む| Inst
  Orch -->|選んで読む| Sk
  Orch -->|スクリプトを実行| Box
  Orch -->|呼ぶ| Tools
  Orch -->|呼ぶ| Flows
  Tools -->|読む| Ref
  Tools -->|読む・書く| Case
  Tools -->|読む| Teams
  Flows -->|読む・書く| List
  Flows -->|作る| Send

  classDef person fill:#fde8d8,stroke:#c2703d,color:#111
  classDef core fill:#dbeafe,stroke:#1d4ed8,color:#111
  classDef tool fill:#dcfce7,stroke:#15803d,color:#111
  classDef run fill:#ede9fe,stroke:#6d28d9,color:#111
  classDef data fill:#d5f0ee,stroke:#0f766e,color:#111
  class Eng person
  class Orch,Inst,Sk core
  class Tools,Flows tool
  class Box run
  class Ref,Case,Teams,List,Send data
  linkStyle default interpolate linear
```
````

最終行の `linkStyle default interpolate linear` が線を直線にしている。プレビューで図が出ないときは、この 1 行だけ消す(並びは変わらず、線が曲線になる)。

---

## 3. 「3.2 1工程の中の動き」 図をやめて表にする

mermaid(sequenceDiagram)のブロックを削除し、下の表に差し替える。「どの工程も、同じ形で処理される。」の 1 行と、図の下の箇条書きはそのまま。

```markdown
| 順 | すること | 受け持ち | うまくいかないとき |
|---|---|---|---|
| 1 | 指示語から工程を決め、スキルを 1 つ選ぶ | オーケストレーター | 指示語でなければ案内を返して終わる |
| 2 | 案件の状態を読む | エージェント フロー | 案件が未登録なら案内して止まる |
| 3 | 材料を読む。前の工程の成果物、参照データ、Teams スレッド | コネクタ ツール | 材料が無ければ案内して止まる |
| 4 | 下ごしらえ。絞り込み・照合・下書き・件数 | Python | ― |
| 5 | 判定と文章。下書きを埋め、根拠を添える | LLM | ― |
| 6 | 検算 | Python | 合わなければ直して再実行。それでも合わなければ 要確認 |
| 7 | 成果物を保存し、List に書く値を作って、案件状態 List を更新する | コネクタ ツール、Python、エージェント フロー | 保存に失敗したら 失敗 |
| 8 | 状態、成果物の全文、次の操作を返す | オーケストレーター | ― |
```

---

## 4. Web 検索に触れている 4 行

組織ポリシーにより Web 検索が行われないことが分かったため(insight v1.2、指示文 v1.0h)。

**2.2 構成要素 設定の表 「Web 検索」の行**

```markdown
| Web 検索 | 設定は有効(`enableWebSearch: true`)だが、組織ポリシーにより検索は行われない。どの工程でも使わない(9章) |
```

**4.2 スキルの役割 「insight」の行**

```markdown
| insight | 観点表で見ない所を、AI の一般知識で参考として出す(任意) | Web 検索は使わない。確認先の公式ドキュメントは名前で示し、URL は書かない。採用は Eng が決める |
```

**9. 使わないものと理由 「Web 検索」の行**

```markdown
| Web 検索 | 組織ポリシーにより、設定を有効にしても検索が行われない。判定とチェックは元から構成図と参照データだけを根拠にしているので、影響は技術的な気づきだけ。気づきは AI の学習時点の知識で出し、確認先の公式ドキュメントを製品名とページ名で示す。最新の仕様は人が公式ドキュメントで確認する。特定サイトの登録(公開 Web サイトのナレッジ)も管理者ポリシーでできない |
```

**10. 既知の制約と今後 「Web 検索の実動作」の行**

```markdown
| Web 検索 | 組織ポリシーにより使えないことを確認した(2026-12)。技術的な気づきは Web 検索を使わない作りに改修した。公式ドメインに限った例外が認められれば、Web 検索で公式リンクを添える作りに戻せる。気づきを PoC の評価対象に残すかは別途決める |
```

---

## 5. 「5.2 エージェント フロー」 アーキテクチャレビュー票_Excel作成 の行

行の書き込みに使う Office スクリプトを、個人の OneDrive から参照データフォルダに移したため。

```markdown
| アーキテクチャレビュー票_Excel作成 | テンプレートから送付用フォルダに票を作り、参照データフォルダの Office スクリプトで行を書き込んで、リンクを返す |
```
