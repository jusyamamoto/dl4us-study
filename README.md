# dl4us 学習ログ

東大松尾研究室 [Deep Learning実践開発講座（DL4US）](https://github.com/matsuolab-edu/dl4us) の学習記録リポジトリです。

## 進捗

| Lesson | テーマ | 状態 | ノート |
|--------|--------|------|--------|
| 0 | 機械学習・深層学習のキソ | ✅ ノート完了 | [notes](notes/lesson0.md) |
| 1 | 手書き文字認識（NN入門） | ⬜ 未着手 | [notes](notes/lesson1.md) |
| 2 | 畳み込みニューラルネットワーク (CNN) | ⬜ 未着手 | [notes](notes/lesson2.md) |
| 3 | 系列データで分類・予測（RNN, LSTM） | ⬜ 未着手 | [notes](notes/lesson3.md) |
| 4 | ニューラル翻訳モデル（Seq2Seq, Attention） | ⬜ 未着手 | [notes](notes/lesson4.md) |
| 5 | 画像からキャプション生成 | ⬜ 未着手 | [notes](notes/lesson5.md) |
| 6 | 画像生成（GAN, VAE） | ⬜ 未着手 | [notes](notes/lesson6.md) |
| 7 | ゲーム攻略AI（強化学習, DQN） | ⬜ 未着手 | [notes](notes/lesson7.md) |

### ステータスの凡例

- ⬜ 未着手
- 🔶 進行中
- ✅ 完了

## リポジトリ構成

```
dl4us-study/
├── README.md          ← 進捗管理（このファイル）
├── notes/             ← AIが作成した各Lessonの学習ノート
│   ├── lesson0.md
│   ├── lesson1.md
│   ├── ...
│   └── lesson7.md
└── notebooks/         ← Google Colabで実行した自分のノートブック
    ├── lesson0/
    ├── lesson1/
    ├── ...
    └── lesson7/
```

## 学習の進め方

1. AIがdl4us本体の各Lessonを読み、学習ノート (`notes/lessonX.md`) を作成
2. Google Colabで実際にNotebookを実行し、`notebooks/lessonX/` に保存
3. READMEの進捗テーブルを更新してcommit

## 参考リンク

- [dl4us 本体リポジトリ](https://github.com/matsuolab-edu/dl4us)
- [Keras Documentation](https://keras.io/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
