# CodinoUI

Patched builds of the CodinoUI learning app.

## Latest build

- `CodinoUI-v2.032-one-drawer-fix.apk` - version 2.032 (versionCode 923)
  - Fix: crash when opening a drawer (null checks in the drawer guard were inverted).
  - One drawer at a time is active.
  - v2.028 nav-inset change is reverted.

## Older builds

- `CodinoUI-v2.031-one-drawer.apk` - version 2.031 (versionCode 922)
  - One drawer at a time is active again (backend guard closes other drawers).
  - v2.028 nav-inset change is reverted.

## Older builds

- Rollback of v2.029: drawers can again be open at the same time (previous behaviour).
- Keeps v2.028 nav-inset fix.
- Signed with the debug keystore.
