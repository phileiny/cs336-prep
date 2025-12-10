# CS336 先修自學專案

從零開始，為 Stanford CS336: Language Modeling from Scratch 做準備。

## 為什麼要做這個？

每天都在用 LLM，但對模型內部怎麼運作其實一知半解。Tokenizer 怎麼切的？Attention 為什麼要除以 √d？這些問題答不上來。

CS336 的設計理念很瘋狂——從 tokenizer 寫到 distributed training，全部自己來。但直接跳進去會被打趴，所以先用 Karpathy 的影片系列熱身。

## 學習路線

跟著 [Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy) 的影片系列走：

| 週數 | 主題 | 影片 | 卡關去哪補 |
|------|------|------|-----------|
| Week 1-2 | micrograd | [影片](https://www.youtube.com/watch?v=VMj-3S1tku0) | [3B1B 微積分](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) |
| Week 3-4 | makemore | [播放清單](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) | [3B1B 線代](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)、[PyTorch 教程](https://pytorch.org/tutorials/beginner/pytorch_with_examples.html) |
| Week 5 | GPT | [影片](https://www.youtube.com/watch?v=kCc8FmEb1nY) | [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) |
| Week 6 | 數學補強 | 按需複習 | 回顧前幾週跳過的細節 |
| Week 7 | GPU + CS336 | [Triton 教程](https://triton-lang.org/main/getting-started/tutorials/) | [CS336 課程](https://stanford-cs336.github.io/spring2025/) |

**原則**：先跟著影片做，卡住再去補。不要預先焦慮。

## 進度追蹤

### Week 1-2：micrograd
- [ ] 看完影片
- [ ] 自己實作 `Value` class
- [ ] 能解釋 backpropagation 怎麼運作

### Week 3-4：makemore
- [ ] Part 1: Bigram
- [ ] Part 2: MLP
- [ ] Part 3: BatchNorm
- [ ] Part 4: Backprop 手推
- [ ] Part 5: WaveNet

### Week 5：GPT
- [ ] 看完影片
- [ ] 自己實作 self-attention
- [ ] 能解釋 causal masking 怎麼做

### Week 6：數學補強
- [ ] 複習線性代數（如果還卡）
- [ ] 理解 Adam 優化器公式
- [ ] 回顧之前跳過的細節

### Week 7：GPU + CS336
- [ ] 了解 GPU memory hierarchy
- [ ] 跑過 Triton 的 vector add 範例
- [ ] 開始看 CS336 Assignment 1

## 環境設定

```bash
# 建立虛擬環境
python -m venv .venv
source .venv/bin/activate

# 安裝套件
pip install torch numpy matplotlib jupyter
```

## 相關資源

- 📚 [CS336 課程首頁](https://stanford-cs336.github.io/spring2025/)
- 📝 [我的學習筆記（部落格）](./CS336_Learning_Path_Blog.md)

---

**開始日期**：2025-12-10
