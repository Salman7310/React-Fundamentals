# Memoization

Memoization can reduce repeated computation or avoid rendering when inputs are unchanged. React tools include `memo`, `useMemo`, and `useCallback`, but they do not fix mutable data, broad subscriptions, or expensive native work by themselves.

Use React DevTools or platform profiling to find a real bottleneck. Define clear component boundaries, keep props narrow, and verify that comparisons cost less than the renders they avoid. Profile release-like builds because development behavior can differ.

**Exercise:** Identify a repeated render, record a baseline, apply one targeted optimization, and compare the result.