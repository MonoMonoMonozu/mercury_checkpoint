# 🔮 お名前鑑定士 寿限無
**Jugem the Sentinel**

QuestQueries (QQ) No.02 ｜ [MonoMonoMonozu](https://github.com/MonoMonoMonozu)

---

## 概要

アプリ・キャラクター名の商標リスクをAIが鑑定。🔴🟡🟢の3段階判定に加え、代替名の**語感・提案理由**を説明。鑑定履歴を蓄積して**命名傾向**も分析します。

> **注意**：AIによる参考情報です。正確な商標調査は[J-PlatPat](https://www.j-platpat.inpit.go.jp/)や弁理士にご相談ください。

---

## 機能（v1.5）

- 🔴🟡🟢 リスク判定 ＋ 鑑定理由
- 代替名3案 ＋ **各提案の語感・理由説明**
- 鑑定履歴の蓄積（セッション内）
- 3件以上で**命名傾向を自動分析**（リスク高め・安全傾向・グレー傾向）
- APIキーをlocalStorageに保存

---

## 名前の由来

「寿限無」は落語の演目。語源は仏教経典「無量寿経」のサンスクリット語「アミターユス（阿弥陀如来）」。縁起のいい名前を全部つけてしまう親バカの噺——**名前に迷う人を助ける**このアプリにぴったり。

---

## 使い方

1. [Anthropic Console](https://console.anthropic.com/settings/keys) でAPIキーを取得
2. 「APIキーを設定する」から `sk-ant-` で始まるキーを入力して保存
3. 名前を入力してEnterまたは「鑑定する」

---

## 技術スタック

- Vanilla JS / HTML / CSS（ビルドツール不要）
- Anthropic Claude API（claude-sonnet-4）
- GitHub Pages

---

*QuestQueries — モヤモヤを結晶化したらアプリになった*
