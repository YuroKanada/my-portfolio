+++
title = "16th ACM International Conference on Multimedia Retrieval"
draft = false

# Hugoの公開管理用（未来日で404回避）
date = 2026-04-15T09:00:00+09:00
lastmod = 2026-12-12T09:00:00+09:00

# コンテンツ分類（一覧・表示制御用）
categories = ["publications"]
tags = ["LoRA", "Model Retrieval", "embedding"]
pub_type = "paper"
event_scope = "international"

# 表示用メタデータ（公開制御とは分離）
event_name = "16th ACM International Conference on Multimedia Retrieval（ICMR 2026）"
event_date = 2026-06-16
event_end_date = 2026-06-19
venue = "KIT Royal Tropical Institute"
presentation_date = 2026-06-18
presentation_session = "Brave New Ideas"
event_url = "https://icmr2026.org/index.html"

# 研究情報
authors = ['Yuro Kanada', 'Yuma Oe', 'Huu-Long Pham', 'Makoto P. Kato', 'Hiroaki Ohshima', 'Sumio Fujita', 'Yoshiyuki Shoji']
my_role = "first_author"
topic = "LoRA Embedding"

# 成果物リンク
paper_url = "https://doi.org/10.1145/3805622.3810428"
slide_url = "https://speakerdeck.com/yurokanada/retrieval-of-lora-models-based-on-layer-wise-weight-embedding-without-metadata"
poster_pdf = ""
code_url = "https://github.com/YuroKanada/Retrieval_of_LoRA_Models_based_on_Layer-Wise_Weight_Embedding_without_Metadata"
video_url = "https://youtu.be/TKU3RT_C68Y"
+++

<iframe class="speakerdeck-iframe" frameborder="0" src="https://speakerdeck.com/player/e84df584bbaa4ab7b8ba39ba1df5db58" title="Retrieval of LoRA Models based on Layer-Wise Weight Embedding without Metadata" allowfullscreen="true" allow="web-share" style="border: 0px; background: padding-box padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" data-ratio="1.7777777777777777"></iframe>

## 概要

2026年6月にオランダのアムステルダムで開催された {{< param event_name >}} にて、

**「Retrieval of LoRA Models based on Layer-Wise Weight Embedding without Metadata」**

というタイトルの論文を発表しました。

論文は、マルチメディア検索の新しい発想を重視する {{< param presentation_session >}} トラックに採択されました。

画像生成AIで利用されるLoRAモデルは急速に増えていますが、メタデータや生成画像がない場合、似た画風変換ができるLoRAを探すのは困難です。

本研究では、画風変換LoRAの内部重みから、変換の特徴を表す埋め込みベクトルを得る手法を提案しました。
レイヤごとの重みをベクトル化し、それらをTransformerで処理します。Triplet学習によって、画風の変換傾向が似たLoRA同士が埋め込み空間上で近くなるように学習します。検索時には内部重みから得た埋め込みを比較します。

評価実験では、人手による相対的な類似度判断との一致や、検索結果の順位を評価しました。提案手法で得られた埋め込みは人手の判断と整合し、類似するLoRAを安定して検索できました。

本研究は、画像そのものではなく、それを生成するAIモデルを検索するという新しいマルチメディア検索の方向性を提案しています。

念願だった国際会議に筆頭著者として論文が採択され、大変嬉しく思います。初めて海外で研究を発表できたことも貴重な経験でした。この機会をくださった莊司先生に感謝しています。

本研究は、LoRAモデルの内部重みを対象とした検索という、新しい研究領域への第一歩だと考えています。  
今後はキーワード検索や推薦、著作権保護支援などへ応用を広げながら、「LoRA Weight Embedding」に基づくモデル検索という研究分野を発展・確立していきたいと考えています。

## 発表・投稿情報

{{< publication-info >}}

## 成果物

- [研究関連の実装コード]({{< param code_url >}})
- [論文（ACM Digital Library）]({{< param paper_url >}})
- [発表資料（Speaker Deck）]({{< param slide_url >}})
- [オンライン発表動画（YouTube）]({{< param video_url >}})

## 関連リンク

- [共同研究先での掲載](https://research.lycorp.co.jp/jp/publications/2702)
