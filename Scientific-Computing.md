## FP bit width

- For most case, use FP64 on CPU.
    - FP64 has ~1e16 range of precision.
    - Representing billion to cents already need 1e11.
    - Need 1e2 at the end for rounding.
    - Only 1e3 left for computation. Barely enough.
- Don't use FP80 (a.k.a. `long double` in some compiler), unless you can ensure its availability and use it only for generating non-critical ground-truth for testing. Recommend to have a sizeof check before using.
- For any GPU-related part, usually stick to FP32.
    - Most GeForce cards these days (e.g. Ampere) only has 1/64 FPU for FP64, and no TensorCore support. It may not be much faster than threaded CPU code.
    - Neural network does not care about precision, FP64 won't help. PyTorch AMP, which move some computation to FP16, is also allowed if you know how to use it.
    - Also use FP32 for neural network on CPU, to keep it consistent with GPU results.
        - If vectorized, FP32 has 2x speed on x86 CPU. If not, it uses the same 80-bit x87 FPU as FP64 and won't have perf difference other than reduced memory access.
    - For running non-NN code on GPU, carefully evaluate if it needs FP64, and if GeForce GPU can really provide noticeable speed up.
        - If it's a hard requirement to run on GPU, consider buying last-gen Tesla card with 1:2 or 1:4 FP64 FPU.