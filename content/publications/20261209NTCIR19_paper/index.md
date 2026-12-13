+++
date = 2026-12-09
title = "The 19th NTCIR Conference（NTCIR-19）"
draft = false
summary = "NTCIR-19のModelRetrievalタスクで、生成画像とモデルの内部重みを照合し、画像の画風に使われたLoRAを検索する研究を発表しました。"

categories = ["publications"]
tags = ["LoRA", "Model Retrieval", "Weight-Space Representation", "Multimodal Retrieval"]
pub_type = "paper"
event_scope = "international"

event_name = "The 19th NTCIR Conference on Evaluation of Information Access Technologies（NTCIR-19）"
event_date = 2026-12-08
event_end_date = 2026-12-10
venue = "国立情報学研究所（東京都）"
presentation_date = 2026-12-09
presentation_session = "ModelRetrieval（Task Session 2-B）"
event_url = "https://research.nii.ac.jp/ntcir/ntcir-19/"

paper_type = "Task Paper"
authors = ["Yuro Kanada", "Yuma Oe", "Daichi Sugita", "Yoshiyuki Shoji"]
my_role = "first_author"
topic = "Shizud-AI at the NTCIR-19 ModelRetrieval Task: Weight-Based Image-to-LoRA Retrieval with Global and Token-Level Matching"
paper_url = "https://doi.org/10.20736/0002002554"
paper_pdf = "https://research.nii.ac.jp/ntcir/workshop/OnlineProceedings19/pdf/ntcir/03-NTCIR19-MODELRETRIEVAL-KanadaY.pdf"
+++

<iframe id="ntcir19-slides" class="speakerdeck-iframe" frameborder="0" src="https://speakerdeck.com/player/55df5fb7bc4d420c97bdaf692eea68b2" title="2026_12_09_NTCIR19.pdf" allowfullscreen="true" allow="web-share" style="border: 0px; background: padding-box padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" data-ratio="1.7777777777777777"></iframe>

## 概要

**{{< param topic >}}**

チームShizud-AIとして、クエリ画像に使われた画風変換LoRAを候補の中から探すサブタスクに参加しました。候補のLoRAで画像を生成することなく、クエリ画像と各LoRAの内部重みを直接照合して候補を順位付けします。

画像とLoRAの全体をそれぞれ一つの埋め込みにまとめて比較する **DualAlign** と、画像のパッチとLoRAの重みトークンの対応を捉える **JointMatch** を比較しました。複数の画像エンコーダでJointMatchの検索性能がDualAlignを上回り、NTCIR-19の公式テストセットでも同様の傾向が見られました。

## 発表・投稿情報

{{< publication-info >}}

*Proceedings of the 19th NTCIR Conference on Evaluation of Information Access Technologies* の523–530ページに掲載されました（2026年）。

## 成果物

- [論文PDF]({{< param paper_pdf >}})
- [DOI（10.20736/0002002554）]({{< param paper_url >}})
- [発表資料（ページ上部のスライド）](#ntcir19-slides)

## 関連リンク

- [NTCIR-19 公式プログラム](https://research.nii.ac.jp/ntcir/ntcir-19/program.html)
- [静岡大学情報学部のニュース](https://www.inf.shizuoka.ac.jp/news/6069/)

## 受賞

本発表は、[NTCIR-19 口頭発表賞]({{< relref "/awards/20261210_NTCIR19_oral_presentation_award" >}})を受賞しました。
