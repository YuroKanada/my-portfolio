+++
date = '2026-02-10T00:42:50+09:00'
draft = false
title = "LoRA Triplet Datasetの公開"
+++

画風変換LoRAの類似度を学習・評価するために、筆頭著者として取り組んだ研究で作成した **LoRA Triplet Dataset** をGitHubで公開しました。

<!--more-->

## 公開したデータ

トリプレットは、基準となるLoRAと、それに似ているLoRA、似ていないLoRAを組み合わせた3件組です。モデルが出力する画風の類似性を捉えられるかを検証するために、次のデータを公開しています。

- 生成画像の見た目に基づいて自動で作成した学習・評価用トリプレット
- 人が生成画像を見比べて類似性を判断したトリプレット
- 人の評価に基づくLoRA検索の順位データ
- 実験に使ったLoRAのID、配布元URL、学習・評価の分割情報

公開対象をアノテーションとメタデータに絞り、元のLoRAモデルを取得できるように各モデルの配布元を記載しています。リポジトリには各データの説明と、利用時の引用情報も掲載しています。

## 関連リンク

- [LoRA Triplet Dataset（GitHub）](https://github.com/shoji-lab/LoRA_triplet_dataset_Kanada)
- [ICMR 2026 論文情報]({{< relref "/publications/20260415ICMR2026_paper" >}})
- [莊司研究室のデータセット公開基盤]({{< relref "/projects/dataset-publishing" >}})
