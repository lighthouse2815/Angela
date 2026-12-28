# Deferred source backup

This branch stores the deferred source from `Angela.zip`.
It preserves the original `dev-in-future` directory contents.
It does not enable these modules in the main workspace.

The original archive remains unchanged on the computer.
One reset token in `apps/ui-server-auth/src/modules/sign-in.test.ts` now uses a sample value.
The test keeps its original assertions and behavior.
Environment files and generated dependencies are not part of this snapshot.

For restoration steps, read `README.md` from the original source.
Full builds need the original workspace packages and dependency catalog.
