RV natively supports critical sections.
Outline the critical section in the region into a function and pass that function to `rv::MarkAsCriticalSection(sectionFunc)` (header rv/annotations.h).
In the vectorized code, `sectionFunc` will be called for each active SIMD lane (SIMD thread) sequentially.