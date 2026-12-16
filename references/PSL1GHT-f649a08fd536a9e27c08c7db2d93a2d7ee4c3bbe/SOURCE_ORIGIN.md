# PSL1GHT ABI reference

- Upstream: https://github.com/ps3dev/PSL1GHT
- Revision pinned by the PPSSPP PS3 source: `f649a08fd536a9e27c08c7db2d93a2d7ee4c3bbe`
- Included files: the two PPU headers plus the `sysutil`, `gcm_sys`, and `lv2`
  wrapper sources that convert callback and thread-entry pointers.

These unmodified headers are included only to document the callback descriptor
conversion and `opd32` layout used by the port. They are not a buildable SDK
copy. The upstream MIT license is retained as `LICENSE`.
