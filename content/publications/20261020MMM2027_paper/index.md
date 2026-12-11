+++
title = "33rd International Conference on Multimedia Modeling"
draft = false

# Hugoの公開管理用（未来日で404回避）
date = 2026-10-20T09:00:00+09:00
lastmod = 2026-12-12T09:00:00+09:00

# コンテンツ分類（一覧・表示制御用）
categories = ["publications"]
tags = ["Low-Rank Adaptation", "Model Retrieval", "Cross-Modal Retrieval", "Training Data Attribution"]
pub_type = "paper"
event_scope = "international"

# 表示用メタデータ（公開制御とは分離）
event_name = "33rd International Conference on Multimedia Modeling（MMM 2027）"
event_date = 2027-01-05
event_end_date = 2027-01-08
venue = "Sokha Angkor Resort, Siem Reap, Cambodia"
event_url = "https://mmm2027.net/"

# 研究情報
paper_type = "Full Paper"
authors = ["Yuro Kanada", "Yoshiyuki Shoji"]
my_role = "first_author"
topic = "Training Image Attribution for LoRA"

# 成果物リンク（開催後または公開準備が整い次第、有効化してURLを追記）
# paper_url = ""
# slide_url = ""
# code_url = ""
+++

<!--
発表資料の公開後、埋め込みコードをここに追加する。
<iframe class="speakerdeck-iframe" src="" title="Which LoRA Was Trained on My Image? Retrieving Candidate LoRAs from Internal Weights"></iframe>
-->

## 概要

2027年1月にカンボジアのシェムリアップで開催される {{< param event_name >}} にて、

**「Which LoRA Was Trained on My Image? Retrieving Candidate LoRAs from Internal Weights」**

というタイトルの論文が {{< param paper_type >}} として採択されました。

本研究では、画像を1枚入力すると、その画像を学習に使った可能性が高い順にLoRAモデルを並べる検索手法を提案しました。
公開されたLoRAのモデル名やタグからは、特定の作品が学習に使われたかを確かめるのは困難です。そこで、LoRAの内部重みを手がかりに、詳しく調べる対象を絞り込みます。

提案手法では、画像とLoRAの内部重みを別々のエンコーダでベクトル化し、同じ埋め込み空間で比較します。
その画像を学習に使ったLoRAと画像の組を正例、それ以外の組を負例として対照学習し、正例のベクトル同士が近づくようにします。
検索時には候補LoRAを事前にベクトル化できるため、候補ごとに画像を生成することなく、入力画像との類似度に基づいてランキングできます。

具体的には、以下の3点を工夫しました。

- OpenCLIPを用いた入力画像のベクトル表現
- Layer-Wise LoRA Encoderによるレイヤごとの内部重みのベクトル化
- 画像とLoRAの両方向で複数の正例を扱う対照学習

未知の画家を含む評価では、上位20件で見つかった正解LoRAの割合が、生成画像を使う比較手法の約30%から、提案手法では約49%に向上しました。学習データの利用や著作権侵害の有無を調べる際に、詳しく確認する候補を絞り込むための手法です。

ICMR 2026に続き、国際会議のFull Paperに主著者として採択されたことを大変嬉しく思います。
これまで取り組んできたLoRAの内部重みに基づくモデル検索を、学習データの監査という新たな課題へ発展させた研究です。
今後も、LoRA Weight Embeddingに基づくモデル検索の応用範囲を広げていきたいと考えています。

## 発表・投稿情報

{{< publication-info >}}

## 成果物

論文PDF、発表資料、実装コードは、MMM 2027の開催後または公開準備が整い次第、このページに追加予定です。

<!--
- [論文PDF](公開後にURLを追記)
- [発表資料](公開後にURLを追記)
- [研究関連の実装コード](公開後にURLを追記)
-->

## 関連リンク

- [静岡大学 莊司研究室による研究紹介](https://shoji-lab.github.io/researches/kanadaMMM2026.html)
