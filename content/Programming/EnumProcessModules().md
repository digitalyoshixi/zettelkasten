---
tags:
  - windows
  - programming
  - win32api
---
Used to load all [[Module]] a process loads. The first module handle is the process's own PE image.
```c
BOOL EnumProcessModules(
	[in] HANDLE hProcess,
	[out] HMODULE *lphModule,
	[in] DWORD cb,
	[out] LPDWORD lpcbNeeded
);
```
- `hProcess` is the [[Handle]] to the process
- `lphModule` is an array that receives the list of module handles`
- `cb` the size of the `lphModule` array in bytes
- `lpcbNeeded` the number of bytes required to store all module handles in `lphModule` array