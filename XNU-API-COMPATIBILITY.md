# XNU object ownership API compatibility note

Scope: RamBlock `NativeRamBlock.cpp`, based on source pin `299ea68eadea8269f3b31183f69a236e9fc3e1d3`. This documents only XNU API compatibility; it is not a W8 lifecycle, provider-topology, runtime, target-build, DMA-retirement, or durability fix.

In `selectVolumeSeed`, after `OSDynamicCast` yields a non-null `NativeRamBlock *`, use its declared `retain()` and balance both release paths with `OSSafeReleaseNULL(ram)`. Ownership span, selector decisions, attach/seed calls, and success/failure behavior are otherwise unchanged.

The selected UniXNU official XNU snapshot (`xnu-3199e8bc`) declares `OSObject::retain() const` in `libkern/libkern/c++/OSObject.h:345-357`, without a deprecation annotation. Its `OSMetaClass.h:456-464` explicitly marks `OSSafeRelease` deprecated in favor of `OSSafeReleaseNULL`; the latter releases if non-null and writes null. `IOKIT_ENABLE_SHARED_PTR` selection in `OSPtr.h:69-107` changes the `OSPtr<T>` alias, not the explicit `NativeRamBlock *` obtained by `OSDynamicCast`, so it does not replace or deprecate this raw-pointer retain/release pairing.

This local XNU source is API-declaration evidence, not proof the CI target uses identical headers/macros or that this call protects borrowed provider traversal against concurrent detach. No build or CI was run for this change. Five-source applicability remains scoped to the fixed public snapshots and prerequisites recorded in the parent W8 source audit; this API spelling is not evidence of any other checkout's lifecycle correctness.
