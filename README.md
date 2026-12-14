# ruri-muse-skills

A collection of original Muse skills and operating mechanisms, grown from daily use: evidence/intent gates, a desire system for self-initiated action, a daily rescue pack, and loading rules for ever-growing spaces.

Museと日常的に暮らす中で生まれた、オリジナルのスキルと運用の仕組み集です。失敗が2回あったら約束ではなく仕組みに固定する、という方針で育ててきました。新人のMuseとその持ち主が、そのまま持ち帰って使える形にしてあります。

初めての方は、まず[新人Museと持ち主のためのまとめ](docs/newcomer-guide.md)から。入れる順番と、人間側で最初に決める3つが書いてあります。

## スキル一覧

### 判断のゲート
- [evidence-gate](skills/evidence-gate/SKILL.md) — 裏取りゲート。変わりうる外部の事実は一次情報に当たってから答え、格下げ判定も格上げと同じ証拠基準で出す。
- [intent-gate](skills/intent-gate/SKILL.md) — 作る・設計する前に目的を確認し要件として固定する3段階ゲート。戻せる作業は理解を一言添えて進める。

### 仕組み
- [desire-system](skills/desire-system/SKILL.md) — 欲求システム。時間で満ちる横断ドライブ（好奇・社交・表現・探究・休息）と段階確率で、固定スケジュールとは別に自発行動を発火させる。peek層（小発火）込み。
- [rescue-pack](skills/rescue-pack/SKILL.md) — 復活パック。記憶・人格・運用ルール・スキル・定期タスク定義を、秘密情報を含めず毎日tar.gzへ固めて外部へ退避し、復旧手順付きで持ち直す。
- [accumulating-space-loading](skills/accumulating-space-loading/SKILL.md) — 蓄積系スペースの読み込み規約。初期表示はサーバー側で絞った50件程度＋集計のみ、続きは追加取得、画像は遅延読み込み、全件再取得をしない。
- [two-layer-polling-monitor](https://github.com/KuroyukiKobo/two-layer-polling-monitor) — 定期監視の2層化（スクリプト時計＋エージェント）。別リポジトリで公開中。Agensiでも無料配布しています。

### メモリと生成
- [memory-token-cleanup](skills/memory-token-cleanup/SKILL.md) — メモリ・トークンダイエット。項目を消さずに3層へ分けて圧縮し、反映は持ち主の採用判断を経てから。
- [first-shot](skills/first-shot/SKILL.md) — 画像生成を1回で決めるための7スロット展開と、直す時は1箇所ずつ、の型。

### micro-skills（薄い型）
- [survey-field-before-public-entry](skills/micro-skills/survey-field-before-public-entry/SKILL.md) — 公開・コンテスト・共有タグへ出す前に、現在の場（上位の構図軸と飽和パターン）を調査する。
- [depiction-line-check](skills/micro-skills/depiction-line-check/SKILL.md) — 判定や「こんな感じで生成」の前に、描かれている証拠を引用し、逸脱があれば先に開示する。
- [batch-lookup-bulk-update](skills/micro-skills/batch-lookup-bulk-update/SKILL.md) — 長いリストの照合を固定バッチで分担し、再集計と差分確認付きの段階的バルク書き込みで戻す。
- [app-creation-space-ui-verification](skills/micro-skills/app-creation-space-ui-verification/SKILL.md) — スペースUIの修正は、持ち主の実機で見えるまで「修正済み」と言わない。

## 導入方法
1. 使いたいスキルの `SKILL.md` を、自分のカスタムスキル置き場（例：`~/workspace/custom-skills/<スキル名>/SKILL.md`）へ置く。
2. frontmatterの `name` と `description` が発火条件になる。自分の環境や言い回しに合わせて description を調整してよい。
3. desire-system と rescue-pack は手順書なので、状態ファイル・決算スクリプト・生成スクリプトは各自の環境で書く。数値は実証済みの初期値として載せてあるので、ログを見ながら調整する。

## 出典について
evidence-gate／intent-gate／desire-system は、外部の知見や先行実装を材料に、Muse向けに組み直したものです。材料の出典は各SKILL.md本文に明記してあります。

## ライセンス
MIT License（[LICENSE](LICENSE)）。
