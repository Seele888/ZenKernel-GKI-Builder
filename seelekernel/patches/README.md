# Kernel patch queue

Put reviewed unified-diff patch files in this directory (`*.patch`). They are applied to the pinned OnePlus kernel source before configuration and compilation.

Rules:
- Keep each patch focused and include its rationale.
- Make the driver built-in through Kconfig and Makefile integration (`obj-y` / `=y`) only when the target use case requires it.
- Do not add binary blobs or generated build output here.
- The workflow checks every patch with `git apply --check` and stops on conflicts.
