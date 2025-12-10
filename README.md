# CS336 先修自學專案

從零開始學習，為 Stanford CS336: Language Modeling from Scratch 做準備。

## 課程資訊

- **課程**：[Stanford CS336](https://stanford-cs336.github.io/spring2025/)
- **目標**：從零實作語言模型，包含 tokenizer、Transformer、分散式訓練

## 學習路線

跟著 [Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy) 的影片系列學習：

| 週數 | 主題 | 影片 |
|------|------|------|
| Week 1-2 | micrograd | [影片](https://www.youtube.com/watch?v=VMj-3S1tku0) |
| Week 3-4 | makemore | [播放清單](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) |
| Week 5 | GPT | [影片](https://www.youtube.com/watch?v=kCc8FmEb1nY) |
| Week 6 | 數學補強 | 按需學習 |
| Week 7 | GPU + CS336 準備 | 課程資料 |

## 專案結構

```
cs336/
├── code/
│   ├── micrograd/    # 自動微分引擎
│   ├── makemore/     # 語言模型
│   └── gpt/          # Transformer
├── progress/         # 學習進度
└── resources/        # 學習資源
```

## 環境設定

```bash
# 啟動虛擬環境
source .venv/bin/activate

# 安裝套件
pip install torch numpy matplotlib jupyter
```

## 開始日期

2025-12-10
