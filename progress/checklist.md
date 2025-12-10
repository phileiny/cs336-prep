# CS336 先修學習檢查清單

## Week 1-2: micrograd

**影片**：[The spelled-out intro to neural networks and backpropagation](https://www.youtube.com/watch?v=VMj-3S1tku0)（約 2.5 小時）

**GitHub**：https://github.com/karpathy/micrograd

### 學習目標
跟著影片從零實作一個自動微分引擎

### 進度
- [ ] 看完影片 Part 1：導數基礎
- [ ] 看完影片 Part 2：Value 類別實作
- [ ] 看完影片 Part 3：反向傳播實作
- [ ] 看完影片 Part 4：神經網路層
- [ ] **自己從頭重寫一次 micrograd**（不看程式碼）

### 完成標準
能回答：
- [ ] 什麼是計算圖（computational graph）？
- [ ] chain rule 怎麼用在反向傳播？
- [ ] 為什麼要 `.zero_grad()`？

---

## Week 3-4: makemore

**影片播放清單**：[Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)

**GitHub**：https://github.com/karpathy/makemore

### Part 1: Bigram（約 1 小時）
- [ ] 看完影片
- [ ] 實作 bigram 語言模型
- [ ] 理解 negative log likelihood loss

### Part 2: MLP（約 1.5 小時）
- [ ] 看完影片
- [ ] 實作 MLP 語言模型
- [ ] 理解 embedding 概念

### Part 3: BatchNorm（約 1.5 小時）
- [ ] 看完影片
- [ ] 實作 batch normalization
- [ ] 理解為什麼需要正規化

### 完成標準
能回答：
- [ ] 語言模型在預測什麼？
- [ ] Embedding 是什麼？
- [ ] BatchNorm 解決什麼問題？

---

## Week 5: Let's build GPT

**影片**：[Let's build GPT: from scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)（約 2 小時）

**GitHub**：https://github.com/karpathy/nanoGPT

### 進度
- [ ] 看完影片 Part 1：資料準備
- [ ] 看完影片 Part 2：Bigram baseline
- [ ] 看完影片 Part 3：Self-attention
- [ ] 看完影片 Part 4：Multi-head attention
- [ ] 看完影片 Part 5：完整 Transformer block
- [ ] **自己從頭重寫一次**（不看程式碼）

### 完成標準
能回答：
- [ ] Self-attention 在做什麼？
- [ ] 為什麼要除以 √d_k？
- [ ] Causal mask 為什麼是上三角？

---

## Week 6: 數學補強（按需學習）

如果前面有卡住，這週補強

### 線性代數（如果需要）
- [ ] 看 3Blue1Brown 線性代數系列
- [ ] 理解矩陣乘法的幾何意義

### 機率（如果需要）
- [ ] 理解 softmax
- [ ] 理解 cross-entropy loss

---

## Week 7: GPU + CS336 準備

### GPU 概念
- [ ] 讀 CS336 Lecture 5 slides
- [ ] 理解 memory hierarchy
- [ ] 理解 FlashAttention 基本概念

### 環境準備
- [ ] 註冊雲端 GPU 平台（RunPod / Lambda）
- [ ] 確認能跑 PyTorch + CUDA
- [ ] 看 CS336 Assignment 1 要求

---

## 最終自我檢測

完成所有週後，確認能回答：

### 基礎
- [ ] 反向傳播怎麼計算梯度？
- [ ] 為什麼需要 `.zero_grad()`？

### 語言模型
- [ ] 什麼是 perplexity？
- [ ] Embedding 的維度怎麼選？

### Transformer
- [ ] Attention 公式是什麼？
- [ ] Multi-head 有什麼好處？
- [ ] Positional encoding 為什麼需要？

### 準備 CS336
- [ ] 能手寫 Linear layer（不用 nn.Linear）
- [ ] 能手寫 Softmax
- [ ] 能手寫 Self-attention
