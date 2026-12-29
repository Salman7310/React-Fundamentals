# Rendering Performance

Smooth interfaces depend on JavaScript work, native layout and drawing, image decoding, animations, and device resources. A slow screen may be limited by any of these, so diagnose rather than guessing.

Profile on representative physical devices and production-like builds. Reduce unnecessary state updates, expensive render-time calculations, oversized images, and avoidable work on interaction paths. Prefer native-driven or worklet-based animation approaches when appropriate, while checking library compatibility and complexity.

**Exercise:** Profile a scrolling screen, identify whether JS or UI work dominates, and propose the smallest measurable fix.