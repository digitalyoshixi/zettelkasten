---
tags:
  - programming
  - windows
  - win32api
---
```c
DWORD GetModuleBaseNameA(
  [in]           HANDLE  hProcess,
  [in, optional] HMODULE hModule,
  [out]          LPSTR   lpBaseName,
  [in]           DWORD   nSize
);
```
- `hProcess` is a [[Handle]] to the process
- `hModule` is a [[Handle]] to the module, if null then the function returns the name of the file used to create the process
- `lpBaseName` is a pointer to the buffer that receives the base name of the module
- `nSize` is the size of the `lpBaseName` buffer