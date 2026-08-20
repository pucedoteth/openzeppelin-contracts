---
'openzeppelin-solidity': patch
---

`RLP`: Reject inputs that hold trailing bytes after a complete data item. `readUint256` and `readBytes` (and therefore `readBool`, `readBytes32`, `readString` and all the `decode*` entry points) now require the decoded item to span the whole input, matching the check `readList` already performed for lists.
