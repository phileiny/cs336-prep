# Stanford CS336 先修補強學習路徑

> **課程名稱**：CS336 - Language Modeling from Scratch  
> **學校**：Stanford University  
> **課程網站**：https://stanford-cs336.github.io/spring2025/  
> **YouTube Playlist**：Stanford CS336 Playlist  
> **GitHub**：https://github.com/stanford-cs336

---

## 課程概覽

CS336 是一門從零開始建構語言模型的硬核課程，靈感來自作業系統課程從頭建立 OS 的教學方式。課程涵蓋資料收集與清理、Transformer 架構、模型訓練、評估與部署的完整流程。

### 課程負擔
- **學分**：5 units
- **每週時間**：20-25 小時
- **總時長**：10 週
- **特色**：代碼量比一般 AI 課程多至少一個數量級

### 五個 Assignment

| Assignment | 內容 | 難度關鍵 |
|------------|------|---------|
| A1 Basics | 實作 BPE tokenizer、Transformer、Adam optimizer | 只能用 PyTorch primitives，不能用 `torch.nn.Linear` |
| A2 Systems | FlashAttention2（Triton）、分散式訓練 | GPU kernel 開發、DDP |
| A3 Scaling | IsoFLOP 擬合 scaling law | 理論理解 |
| A4 Data | Common Crawl 處理、過濾、去重 | 大規模資料工程 |
| A5 Alignment | SFT、GRPO、強化學習微調 | RL 概念 |

---

## 官方先修要求

### 1. Python 程式能力
- 課程作業以 Python 為主
- 幾乎不提供 scaffolding
- 需要紮實的軟體工程能力

### 2. 深度學習與系統優化經驗
- 熟悉 PyTorch
- 了解 memory hierarchy 等系統概念
- 需要讓模型在多機 GPU 上高效運行

### 3. 數學基礎
- **微積分、線性代數**（MATH 51, CME 100 等級）
  - 矩陣/向量符號與運算
- **機率統計**（CS 109 等級）
  - 機率、高斯分佈、期望值、標準差

### 4. 機器學習基礎
- 相當於 CS221、CS229、CS230、CS124、CS224N 的程度
- 熟悉 ML 與深度學習基礎

---

## 階段一：基礎補強（2-3 週）

### 1.1 PyTorch 進階操作

**目標**：能不依賴高階 API 手寫神經網路層

**學習資源**：
- [PyTorch 官方教程 - Learning PyTorch with Examples](https://pytorch.org/tutorials/beginner/pytorch_with_examples.html)
- 從純 numpy 寫到 autograd 的完整過程

**練習項目**：
- 手寫 Linear layer（不用 `torch.nn.Linear`）
- 手寫 ReLU activation
- 手寫 Softmax function
- 實作簡單的前向傳播和反向傳播

**需掌握的概念**：
- `torch.Tensor` 的 stride、contiguous 概念
- Broadcasting 規則
- `einsum` 操作
- `view()` vs `reshape()` 差異
- In-place operations

### 1.2 線性代數複習

**重點內容**：
- 矩陣乘法、轉置、逆矩陣
- 特徵值分解（概念）
- SVD 奇異值分解（概念）
- Batch matrix multiplication（BMM）
- 矩陣的 rank 與線性獨立

**推薦資源**：
- [3Blue1Brown - Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)（YouTube 免費，強烈推薦）
- Gilbert Strang 的 MIT 線性代數課程

### 1.3 機率統計

**重點內容**：
- 條件機率、Bayes 定理
- 期望值（Expectation）、變異數（Variance）
- 常見分佈：Gaussian、Bernoulli、Categorical
- Maximum Likelihood Estimation (MLE)
- Cross-entropy loss 的數學意義
- KL divergence

**推薦資源**：
- [StatQuest YouTube Channel](https://www.youtube.com/c/joshstarmer)
- CS 109 課程資料

---

## 階段二：深度學習核心（3-4 週）

### 2.1 神經網路基礎

**學習資源**：
- [Stanford CS231n](http://cs231n.stanford.edu/) 前幾講
  - 特別是 backpropagation 章節
- [Andrej Karpathy - Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)（強烈推薦）

**Karpathy 系列學習順序**：

1. **micrograd**
   - 手寫自動微分引擎
   - 理解計算圖與反向傳播
   - [GitHub repo](https://github.com/karpathy/micrograd)

2. **makemore**
   - 手寫字元級語言模型
   - 從 bigram 到 MLP 到 RNN
   - [GitHub repo](https://github.com/karpathy/makemore)

3. **nanoGPT**
   - 手寫完整 GPT
   - [GitHub repo](https://github.com/karpathy/nanoGPT)

**需掌握的概念**：
- Forward pass / Backward pass
- Chain rule 在神經網路中的應用
- Gradient descent 與變體
- Overfitting / Regularization
- Batch normalization / Layer normalization

### 2.2 Transformer 架構

**必讀論文**：
- [Attention is All You Need](https://arxiv.org/abs/1706.03762)（原始論文）

**圖解教程**：
- [Jay Alammar - The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Jay Alammar - The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/)

**核心公式**：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

**需要深入理解的細節**：

| 概念 | 要點 |
|------|------|
| Self-attention | Q、K、V 的來源與意義 |
| Scaled dot-product | 為什麼要除以 √d_k |
| Multi-head attention | head 數量的影響、concat 與 projection |
| Positional encoding | 為什麼需要、sinusoidal vs learned |
| Layer normalization | 與 batch norm 的差異、Pre-LN vs Post-LN |
| Residual connection | 梯度流動、訓練穩定性 |
| Causal masking | 實現方式、為什麼 decoder 需要 |
| Feed-forward network | 結構、activation function 選擇 |

**實作練習**：
- 用純 PyTorch tensor 操作寫 self-attention
- 實作 multi-head attention（不用 `torch.nn.MultiheadAttention`）
- 實作 causal mask

### 2.3 優化器原理

**演進路徑**：
```
SGD → Momentum → RMSprop → Adam → AdamW
```

**Adam 數學公式**：
```
m_t = β₁ * m_{t-1} + (1 - β₁) * g_t          # First moment
v_t = β₂ * v_{t-1} + (1 - β₂) * g_t²         # Second moment
m̂_t = m_t / (1 - β₁^t)                       # Bias correction
v̂_t = v_t / (1 - β₂^t)                       # Bias correction
θ_t = θ_{t-1} - α * m̂_t / (√v̂_t + ε)        # Update
```

**需要理解**：
- Momentum 的物理意義
- Adaptive learning rate 的好處
- 為什麼需要 bias correction
- AdamW 與 Adam 的差異（weight decay vs L2 regularization）
- Learning rate scheduling 策略：warmup、cosine decay

**推薦資源**：
- [Sebastian Ruder - An overview of gradient descent optimization algorithms](https://ruder.io/optimizing-gradient-descent/)

---

## 階段三：系統與 GPU（2-3 週）

### 3.1 GPU 基礎概念

**CPU vs GPU 架構差異**：
- CPU：少量強核心，優化延遲
- GPU：大量弱核心，優化吞吐量

**Memory Hierarchy**：
```
Registers (fastest) → Shared Memory → L1/L2 Cache → Global Memory → Host Memory (slowest)
```

| 記憶體類型 | 大小 | 延遲 |
|-----------|------|------|
| Registers | KB 級 | 1 cycle |
| Shared Memory | 數十 KB | ~20 cycles |
| Global Memory | 數十 GB | ~400 cycles |

**關鍵概念**：
- Memory bandwidth vs Compute throughput
- Memory-bound vs Compute-bound operations
- Coalesced memory access
- Bank conflicts
- Occupancy

**資源**：
- [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)（概念章節）
- CS336 Lecture 5 slides

### 3.2 Triton 入門

> ⚠️ 這是 Assignment 2 的核心，建議提前接觸

**什麼是 Triton**：
- OpenAI 開發的 GPU 程式語言
- 比 CUDA 更高階，更易上手
- 用 Python-like 語法寫 GPU kernel

**官方資源**：
- [Triton 官方教程](https://triton-lang.org/main/getting-started/tutorials/index.html)

**學習順序**：
1. Vector Addition kernel
2. Fused Softmax kernel
3. Matrix Multiplication kernel
4. Flash Attention（進階）

**核心概念**：
- Block 與 Grid
- Tiling 策略
- Memory coalescing in Triton
- Autotuning

### 3.3 分散式訓練概念

**Data Parallelism 原理**：
- 每個 GPU 持有完整模型副本
- 不同 GPU 處理不同 batch 的資料
- 梯度同步後更新

**Gradient Synchronization**：
- All-reduce 操作
- Ring-allreduce 演算法

**進階主題**（A2 會涉及）：
- Distributed Data Parallel (DDP)
- Optimizer state sharding (ZeRO)
- Model parallelism（概念）
- Pipeline parallelism（概念）

**資源**：
- [PyTorch Distributed Overview](https://pytorch.org/tutorials/beginner/dist_overview.html)

---

## 建議的每週時間表

| 週數 | 主題 | 預計時間 | 產出 |
|------|------|----------|------|
| Week 1 | PyTorch 進階 + 線性代數 | 15 hr | 手寫 Linear、ReLU、Softmax |
| Week 2 | 機率統計 + 神經網路基礎 | 15 hr | 理解 backprop |
| Week 3 | Karpathy micrograd + makemore | 15 hr | 完成 micrograd |
| Week 4 | Transformer 論文 + 實作 | 15 hr | 手寫 self-attention |
| Week 5 | 優化器 + Karpathy nanoGPT | 15 hr | 手寫 Adam |
| Week 6 | GPU 概念 + Triton 入門 | 15 hr | 完成 vector add kernel |
| Week 7 | 分散式訓練 + 總複習 | 15 hr | 理解 DDP |

**總計**：約 100 小時

---

## 開始 CS336 前的自我檢測

### PyTorch
- [ ] `tensor.view()` 和 `tensor.reshape()` 差在哪？
- [ ] 什麼情況下 tensor 不是 contiguous？
- [ ] 如何用 einsum 寫 batch matrix multiply？
- [ ] `torch.no_grad()` 和 `tensor.detach()` 差在哪？

### Transformer
- [ ] 為什麼 attention score 要除以 √d_k？
- [ ] Multi-head 的 head 數量如何影響計算量？
- [ ] Causal masking 怎麼實現？為什麼需要？
- [ ] Pre-LN 和 Post-LN 差在哪？

### 優化器
- [ ] Adam 的兩個 momentum (β₁, β₂) 分別做什麼？
- [ ] 為什麼需要 bias correction？
- [ ] AdamW 解決了什麼問題？

### 系統
- [ ] GPU 的 shared memory 比 global memory 快多少倍？
- [ ] 什麼是 memory-bound operation？
- [ ] FlashAttention 省記憶體的核心原理是什麼？

---

## 學習成本估算

### 時間成本
- 先修補強：約 100 小時（7 週）
- 正式課程：約 200-250 小時（10 週）
- **總計**：300-350 小時

### 金錢成本

**GPU 雲端費用**（自學者）：

| 平台 | H100 價格 | 連結 |
|------|-----------|------|
| RunPod | $1.99-$2.99/hr | https://runpod.io/pricing |
| Lambda Labs | $2.49-$3.29/hr | https://lambda.ai/pricing |
| Paperspace | $2.24/hr | https://www.paperspace.com/pricing |
| Together | $2.85/hr (min 8 GPUs) | https://www.together.ai/blog/instant-gpu-clusters |

**預估**：
- 整門課約需 30-50 GPU 小時
- 費用約 **$60-150 USD**（約 NT$2,000-5,000）

**省錢建議**：
- 在 CPU 上先 debug 正確性
- 只在需要訓練或 benchmark 時使用 GPU

### 官方學費（Stanford Online）
- **$7,570 USD**（如需學分）

---

## 額外建議

1. **開一個 GitHub repo** 記錄練習，之後寫 A1 會用到

2. **找學習夥伴** — 課程允許 study group，可以互相討論

3. **提前設好環境**：
   - 註冊 RunPod 或 Lambda Labs 帳號
   - 確認能跑 PyTorch + CUDA
   - 熟悉 SSH 連線與遠端開發

4. **看 Spring 2024 版本**：
   - https://stanford-cs336.github.io/spring2024/
   - 可以先看去年的 assignment 感受難度

5. **加入社群**：
   - 課程 Slack（如果開放）
   - Twitter/X 上追蹤 Percy Liang、Tatsunori Hashimoto

---

## 參考連結整理

### 課程資源
- 課程首頁：https://stanford-cs336.github.io/spring2025/
- GitHub：https://github.com/stanford-cs336
- Lecture 程式碼：https://github.com/stanford-cs336/spring2025-lectures
- 2024 版本存檔：https://stanford-cs336.github.io/spring2024/

### 先修資源
- PyTorch 教程：https://pytorch.org/tutorials/
- 3Blue1Brown 線性代數：https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab
- Karpathy Neural Networks: Zero to Hero：https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ
- The Illustrated Transformer：https://jalammar.github.io/illustrated-transformer/
- Triton 教程：https://triton-lang.org/main/getting-started/tutorials/

### 論文
- Attention is All You Need：https://arxiv.org/abs/1706.03762
- FlashAttention：https://arxiv.org/abs/2205.14135
- FlashAttention-2：https://arxiv.org/abs/2307.08691

---

*最後更新：2025-12*
