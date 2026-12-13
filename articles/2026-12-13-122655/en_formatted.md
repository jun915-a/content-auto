# The GradScaler Implosion: How Filtered-Out NaNs Became NaN Weights

*Insert header image here*

Discover how a subtle bug in PyTorch's mixed-precision training turned filtered-out NaN gradients into corrupted NaN weights, destroying large language model runs.

## 🔑 The Core of This Topic
When training large language models in mixed precision, PyTorch uses GradScaler to prevent underflow. A critical bug involving filtered-out NaN gradients corrupted the internal state, silently turning zeros into catastrophic NaN weights.

## ⚡ 5-Second Key Points
- **Point 1**: GradScaler prevents gradient underflow in FP16.
- **Point 2**: Inf/NaN gradients are usually skipped safely.
- **Point 3**: A hidden bug caused filtered values to corrupt states.
- **Point 4**: Optimizer steps applied corrupted updates.
- **Point 5**: Entire training runs collapsed unexpectedly.

## 📈 Detailed Breakdown
**Mixed Precision Scaling**
FP16 lacks the dynamic range of FP32, causing small gradients to round down to zero. GradScaler multiplies losses to keep gradients visible, then unscales them before the optimizer step.

**The NaN Propagation**
When gradients contain NaNs, the scaler skips the step and reduces the scale factor. However, a flaw in state tracking caused corrupted tensors to persist, infecting subsequent iterations.

> 💡 Insight: Even battle-tested framework abstractions can harbor catastrophic edge cases during long training runs.

## 🎯 Real-World Impact
- Massive waste of GPU compute resources and electricity
- Sudden and unexplained crashes in large model training pipelines
- Heightened vigilance needed for custom gradient clipping logic

## ✨ Conclusion
Robust machine learning infrastructure requires rigorous monitoring of internal optimizer states to catch silent gradient corruption before it ruins entire models.
