---
tags:
  - win32api
  - programming
  - windows
---
```c
BOOL EnumProcess(
	[out] DWORD *lpidProcess,
	[in] DWORD cb,
	[out] LPDWORD lpcbNeeded
)
```
- `lpidProcess` is a pointer to the `pProcessIds` array that has list of process identifiers
- `cb` is the size of `pProcessIds` array in bytes
- `lpcdNeeded` is the number of bytes returned in the `pProcessIds` arary