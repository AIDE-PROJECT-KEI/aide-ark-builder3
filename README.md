# AIDE ARK BUILDER 3 ― 話すだけで、誰でもアプリが作れる

> **自律的に進める。独立して検証する。必要なときには止まる。**
> Gemini が意図を理解し、AIDEARK DIRECTOR™ がそれを現実にする。

![AIDE ARK BUILDER 3](00_logo.jpg)

プログラミングを知らなくても、ふだんの言葉で3行書くだけで、本当に動くアプリが作れる自律開発プラットフォームです。
Google AIチャレンジ応募作品（AIDE ARK Inc.／AIDE PROJECT）。

---

## 今回の実証

| アプリ | 依頼 | 結果 |
|---|---|---|
| 小遣い帳 | 3行の日本語 | ✅ 独立完成検証 PASS |
| カレンダー | 3行の日本語 | ✅ 独立完成検証 PASS |

- 開発・動作環境：普通のノートパソコン（Windows）＋クラウドのAI（Google Gemini）
- 全768件の回帰試験と、Gemini 実APIでの連続対話を確認済み

## 使い方は4ステップ

### 1. ふだんの言葉で3行入力
![プロンプト](01_prompt.jpg)

### 2. Gemini と相談する
Gemini が一問ずつ質問し、答えに合わせて次の質問を考えます。迷ったら「すべてGeminiにお任せ」。

![Geminiの質問1](02_gemini_question1.jpg)
![Geminiの質問2](03_gemini_question2.jpg)

### 3. 完成イメージを確認して、OKを押す
開発の前に、Gemini が完成イメージと正式な要件を提示します。

![完成イメージ](04_completion_image.jpg)

### 4. あとは任せるだけ
AIDE ARK 独自の DIRECTOR が、Gemini の推論力を使って計画し、開発を自動で進めます。

![開発中](05_director_developing.jpg)

## 完成したアプリ

![小遣い帳](08_pocket_money_app.jpg)
![カレンダー](09_calendar_app.jpg)

---

## DIRECTOR™ INSIDE ― 3つの保証原則

| 原則 | 内容 |
|---|---|
| **Autonomous Orchestration**<br>自律的なタスク統括 | 計画・指揮・実行・分析・修正を一貫して統括する |
| **Independent Verification**<br>独立した完成検証 | AIの「できました」に頼らず、独立した検証に合格したものだけを完成とする |
| **Controlled Execution**<br>制御された自律実行 | 進展がある限り改善を続け、進展がなければ自ら HOLD する。人はいつでも介入できる |

### 独立した完成検証
![独立完成検証 PASS](07_independent_verification_pass.jpg)

### インテリジェントHOLD
同じ失敗が進展なく続くと、DIRECTOR が自ら開発を保留します。成果物と証跡は保持されます。

![HOLD](06_intelligent_hold.jpg)

## 構成

```
ユーザー（ふだんの言葉で3行）
   ↓
Gemini ─ 対話で要件を整理 ・ 完成イメージを提示
   ↓ 本人が承認
AIDEARK DIRECTOR™ × Gemini ─ 計画 ・ 指揮 ・ 分析 ・ 修正
   ↓
コーディングエージェントが開発
   ↓
独立完成検証 ─ PASS：完成 ／ 進展あり：修正を続行 ／ 進展なし：HOLD
   ↓
完成したアプリ ＋ 証跡（承認した指示・検証結果・Git履歴）
```

推論プロバイダーとモデルは設定画面で選べます（今回は Google Gemini / gemini-3.5-flash-lite）。

![LLM設定](10_llm_settings.jpg)

---

## 開発

**AIDE ARK Inc.**（研究部門：AIDE PROJECT）

本リポジトリは作品紹介用です。ソースコードは公開していません。

© 2026 AIDE ARK Inc. All rights reserved.
