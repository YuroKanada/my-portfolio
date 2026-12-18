+++
date = 2026-12-18
draft = false
title = "LoRA Scale Profiling Datasetの公開"
+++

画像生成LoRAの適用強度（スケール）を変えたときに生成画像がどう変わるかを予測するためのベンチマーク **LoRA Scale Profiling Dataset** をGitHubで公開しました。IEEE BigComp 2027に採択された筆頭著者論文で構築したデータセットです。

<!--more-->

## 公開したデータ

Stable Diffusion 1.5向けのLoRA 1,500件を対象に、各LoRAに4種類のテキストプロンプトを用意しました。計6,000組のLoRAとプロンプトについて、5段階のスケールで生成した画像を評価し、指標ごとにシード間で平均したスコアを公開しています。

- LoRAを適用していない画像からの変化量（DINOv3）
- プロンプトに対する画像の好ましさ（HPSv3）
- 画像の美的品質と視覚的品質（Q-ReAlign）

LoRAの重みとプロンプトを入力として、画像を生成する前にスケールごとのスコアを予測する手法の学習・評価に使えます。学習用1,000件と評価用500件の分割、プロンプト、評価スコア、元モデルの配布元とSHA-256を収録しています。

## 公開の意義

同じLoRAでも、プロンプトや重視する画像の特性によって、適したスケールは変わります。たとえば、LoRAの特徴を強く出したい場合と、画質を保ちながら控えめに効かせたい場合では、試したい強さが異なります。画像を生成する前にスケールごとの傾向を予測できれば、試す設定を絞り、制作時間や計算の負担を減らすことにつながります。

測定済みのスコアと固定のデータ分割を公開することで、研究者やツール開発者は、大量の画像生成と評価をやり直す負担を抑えながら、同じ条件で予測手法を比較できます。制作の目的に合わせたスケール選びを支援するツールの開発や検証にも使えます。

## 関連リンク

- [LoRA Scale Profiling Dataset（GitHub）](https://github.com/shoji-lab/LoRA_scale_profiling_dataset_Kanada)
- [IEEE BigComp 2027 論文情報]({{< relref "/publications/20261207BigComp2027_paper" >}})
- [予測手法の実装（Profile_LoRA）](https://github.com/YuroKanada/Profile_LoRA)
- [莊司研究室のデータセット公開基盤]({{< relref "/projects/dataset-publishing" >}})
