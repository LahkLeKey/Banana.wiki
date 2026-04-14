# Why We Use A Wrapper

> Read the [Wiki Home](Home.md) for more details.

Related pages: [How A Request Works](How-A-Request-Works.md), [How The Database Step Works](How-The-Database-Step-Works.md)

This page explains the wrapper idea in simple terms.

## Problem

If the managed app calls native internals directly, every internal native change can break the app.

## Solution

Use one stable wrapper layer as the only native entry point.

That means:

- managed code talks to wrapper only,
- wrapper talks to core and dal,
- core and dal can evolve without breaking consumers as easily.

## Benefits

- safer refactors,
- fewer breaking changes,
- clearer ownership of memory and status codes,
- easier onboarding for new contributors.

## Rule Of Thumb

When you add native behavior:

1. Put logic in core or dal.
2. Expose only required functions through wrapper.
3. Keep managed callers on wrapper exports.
