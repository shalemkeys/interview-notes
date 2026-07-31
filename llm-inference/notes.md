# Interview Notes — Atlas LLM Inference Engine

## The One-Line Answer
"I built an LLM inference engine implementing FlashAttention, KV cache, continuous batching, and INT8 quantisation — all from scratch in Python/NumPy. 61 tests passing."

---

## Why This Architecture?

**Why FlashAttention?**
Naive attention is O(N²) memory — the attention matrix grows quadratically with sequence length. At seq_len=512, naive attention uses 8MB just for the attention matrix. FlashAttention tiles the computation to stay within fast SRAM, reducing memory to O(N). On GPU with limited HBM bandwidth, this translates directly to latency improvement.

**Why continuous batching over static batching?**
Static batching waits for a full batch before processing. If requests arrive at different times, the GPU sits idle. Continuous batching processes tokens as they arrive — new requests join the batch mid-generation. This keeps GPU utilisation high.

**Why INT8 quantisation?**
FP32 weights use 4 bytes per parameter. INT8 uses 1 byte — 4x compression. For a 7B parameter model, that's 28GB → 7GB. The accuracy loss is ~1.3-1.6% relative error with 37-38 dB SNR, which is acceptable for most inference tasks.

---

## Biggest Mistake Made
The FlashAttention implementation initially had the outer/inner loop order inverted in the tiled computation. The attention scores were computed incorrectly — the test `test_matches_naive_attention` caught this because it compares FlashAttention output against naive attention numerically.

---

## Honest Limitation
There is no real model. Token generation is random. All throughput numbers reflect the infrastructure (batching logic, serving layer) not actual LLM inference. A real implementation would load model weights and run matrix multiplications. The algorithms are correct — the hardware context is missing.

---

## What Did Benchmarking Reveal?
FlashAttention is **slower than naive attention at short sequence lengths on CPU** (0.34x at seq_len=64). The tiling overhead dominates when the sequence is short enough to fit in cache anyway. The benefit only emerges at longer sequences. This is the honest result — the original paper's speedups are on A100 GPU with HBM bandwidth constraints, not CPU.

---

## Staff Engineer Questions

**"Your KV cache is full and a new request arrives — what is your eviction strategy?"**

LRU eviction. The least recently accessed sequence is evicted. The evicted sequence must recompute its KV pairs from scratch on the next request — this is the latency cost of eviction. An alternative is prefix caching (keep the system prompt KV pairs, evict only the per-request portion).

**"Walk me through the memory layout of your attention kernel."**

Naive: Q, K, V matrices (seq_len × d_head each) plus the attention matrix (seq_len × seq_len). Total: O(N²) for the attention matrix. FlashAttention: processes in tiles of size BLOCK_SIZE. At any time, only two tiles of Q and K are in memory plus the output tile. Total: O(N × d_head) — linear in sequence length.

**"Where does your implementation lose to vLLM?"**

Everywhere that matters for production: no real model weights, no CUDA kernels, no PagedAttention, no tensor parallelism, no speculative decoding. vLLM is a production system built by a team. This is an educational implementation that demonstrates the algorithms correctly on CPU.
