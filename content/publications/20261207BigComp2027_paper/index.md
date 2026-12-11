+++
title = "2027 IEEE International Conference on Big Data and Smart Computing"
draft = false

# Hugoの公開管理用（未来日で404回避）
date = 2026-12-07T09:00:00+09:00
lastmod = 2026-12-12T09:00:00+09:00

# コンテンツ分類（一覧・表示制御用）
categories = ["publications"]
tags = ["Low-Rank Adaptation", "Weight Space Learning", "Model Profiling", "Image Generation"]
pub_type = "paper"
event_scope = "international"

# 表示用メタデータ（公開制御とは分離）
event_name = "2027 IEEE International Conference on Big Data and Smart Computing（IEEE BigComp 2027）"
event_date = 2027-01-25
event_end_date = 2027-01-28
venue = "Fukuoka International Congress Center, Fukuoka, Japan"
event_url = "https://bigcomp2027-website.pages.dev/"

# 研究情報
paper_type = "Full Paper"
authors = ["Yuro Kanada", "Sumio Fujita", "Yoshiyuki Shoji"]
my_role = "first_author"
topic = "Predicting LoRA Scaling Effects from Model Weights and Prompts"

# 成果物リンク（開催後または公開準備が整い次第、有効化してURLを追記）
# paper_url = ""
# slide_url = ""
# code_url = ""
+++

<!--
発表資料の公開後、埋め込みコードをここに追加する。
<iframe class="speakerdeck-iframe" src="" title="Profile LoRA Collections Before Generating Images: Predicting Effects of LoRA Scaling from Model Weights and Prompts"></iframe>
-->

## 概要

2027年1月に福岡で開催される {{< param event_name >}} にて、

**「Profile LoRA Collections Before Generating Images: Predicting Effects of LoRA Scaling from Model Weights and Prompts」**

というタイトルの論文が {{< param paper_type >}} として採択されました。

画像生成LoRAを利用する際、LoRAの適用強度を決めるスケールは生成結果を大きく左右します。
スケールが小さいと学習された特徴が十分に現れず、大きすぎると画質が劣化する場合があります。また、適切なスケールはLoRAやプロンプト、重視する評価観点によって異なります。
そのため、目的に合うスケールを探すには、スケールを変えながら画像を繰り返し生成して比較することになります。

本研究では、ベースモデルとその他の生成設定を固定したうえで、LoRAの内部重みとテキストプロンプトから、画像を生成せずにスケールごとの生成画像の特性を予測する **Weight-first Residual** を提案しました。
提案手法は、5段階のLoRAスケール（0.0、0.4、0.8、1.2、1.6）について、以下の4つの評価指標を予測します。

- LoRAを適用していない画像からの変化量（Image Change）
- 画像の好ましさ（Preference）
- 美的品質（Aesthetic Quality）
- 視覚的品質（Visual Quality）

Weight-first Residualでは、まずLayer-Wise LoRA Encoderを用いて内部重みを解析し、LoRA固有の傾向をプロンプト平均の基準スコアとして予測します。
次に、テキストプロンプトとレイヤごとの重み表現をCross-Attentionで組み合わせ、プロンプトによって生じる変化を残差として予測します。
この基準スコアと残差を加えることで、LoRA・プロンプト・スケールの組み合わせに応じた複数の特性を推定します。

SD 1.5対応の画像生成LoRA 1,500件を対象に、各LoRAの4種類のプロンプトと5段階のスケールを組み合わせ、4指標を測定したベンチマークを構築しました。
1,000件のLoRAを学習に使用し、学習に含まれない500件で評価しました。6つの学習シードでの平均では、最も性能の高かった比較手法に比べ、予測誤差（NRMSE）が約1.7%低下しました。

さらに、スケールごとの予測結果をグラフで提示するアプリケーションを使い、7名を対象に探索的なユーザ実験を行いました。
予測グラフを提示した条件では、1タスクあたりの平均生成枚数が11.64枚から10.07枚に減り（約13.5%減）、平均タスク所要時間が短くなり、参加者が感じた探索負担も下がりました。

大学院に入ってから、LoRAの内部重みからモデルの特徴を捉えることを軸に、研究を積み重ねてきました。今回は、そこで培った重みの表現学習を生かし、多数のLoRAの実利用を支える基盤を目指して、初めてアプリケーションの実装からユーザ評価まで行いました。モデル検索に用いてきた重みの表現を、実際に画像を生成する際のスケール選択にも応用できたことが、自分にとって大きな一歩でした。

## 発表・投稿情報

{{< publication-info >}}

## 成果物

論文PDF、発表資料、実装コードは、IEEE BigComp 2027の開催後または公開準備が整い次第、このページに追加予定です。

<!--
- [論文PDF](公開後にURLを追記)
- [発表資料](公開後にURLを追記)
- [研究関連の実装コード](公開後にURLを追記)
-->
