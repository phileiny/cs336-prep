# CS336 先修自學專案

> 目標：跟著 Karpathy 影片系列學習，為 Stanford CS336 做好準備

## 核心理念

**邊做邊學** — 不先背理論，跟著影片一起寫 code，遇到不懂的再查

---

## 環境設定

```bash
# 進入專案目錄
cd /mnt/d/sides/cs336

# 啟動虛擬環境
source .venv/bin/activate

# 安裝套件（CPU 版本）
pip install torch numpy matplotlib jupyter
```

---

## 學習路線（以 Karpathy 影片為主軸）

| 週數 | 主題 | 影片 | 你會學到 |
|------|------|------|----------|
| **Week 1-2** | micrograd | [影片連結](https://www.youtube.com/watch?v=VMj-3S1tku0) | 自動微分、反向傳播、神經網路基礎 |
| **Week 3-4** | makemore Part 1-3 | [播放清單](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) | 語言模型、Embedding、MLP、BatchNorm |
| **Week 5** | Let's build GPT | [影片連結](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Transformer、Self-attention、完整 GPT |
| **Week 6** | 數學補強 | 遇到不懂再補 | 線性代數、機率（按需學習） |
| **Week 7** | GPU + 準備 CS336 | 課程資料 | GPU 概念、環境設定 |

**總計**：約 80-100 小時

---

## 專案結構

```
cs336/
├── .venv/              # Python 虛擬環境
├── progress/           # 學習進度
│   ├── README.md       # 本文件
│   └── checklist.md    # 詳細檢查清單
├── code/
│   ├── micrograd/      # Week 1-2: 自己從零寫
│   ├── makemore/       # Week 3-4: 自己從零寫
│   └── gpt/            # Week 5: 自己從零寫
└── resources/
    └── links.md        # 學習資源
```

---

## 自學建議

### 1. 不要下載原始碼

- **自己從零寫**，不要 clone Karpathy 的 repo
- 跟著影片一行一行打，不要複製貼上
- 這樣才能真正理解每一行在做什麼

### 2. 每個影片的學習流程

```
看 5-10 分鐘 → 暫停 → 自己寫 → 跑起來測試 → 繼續看
```

### 3. 卡住時怎麼辦

1. **先自己想 5 分鐘** — 不要馬上看答案
2. **Google / 問 AI** — 問具體問題，不要問「怎麼寫」
3. **看影片解釋** — Karpathy 通常會解釋為什麼
4. **如果還是不懂** — 記下來，繼續往下看，之後可能會懂

### 4. 學習重點

| 不重要 | 重要 |
|--------|------|
| 看完多少影片 | 能不能自己重寫 |
| 記住所有細節 | 理解核心概念 |
| 一次就懂 | 反覆練習直到懂 |

### 5. 每週結束時

- 嘗試**不看任何資料**，自己重寫一次
- 如果寫不出來，代表還沒真正學會
- 這是正常的，再看一次影片就好

---

## 學習方法

### 每個影片的流程：
1. **看一段**（5-10 分鐘）
2. **暫停，自己寫** — 不要只複製貼上
3. **跑起來** — 確認結果正確
4. **不懂就查** — Google、問 AI、看論文
5. **重複**

### 重點不是「看完」，而是「能自己重寫」

---

## 進度追蹤

- [ ] Week 1-2: micrograd
- [ ] Week 3-4: makemore
- [ ] Week 5: GPT
- [ ] Week 6: 數學補強
- [ ] Week 7: GPU + CS336 準備

---

## 有問題時

可以問的問題範例：
- 「這段程式碼是什麼意思？」
- 「為什麼要除以 √d_k？」
- 「backward() 裡面發生什麼事？」
- 「我卡在 XXX，怎麼解決？」

---

## 開始日期

- 開始：2025-12-10
- 預計完成：2025-01-28
