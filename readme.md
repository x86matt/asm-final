### Build Commands:
```Powershell
llvm-ml64 /c /Fo main.obj main.asm
lld-link /entry:main /subsystem:console /nodefaultlib /out:main.exe main.obj
del main.obj
```