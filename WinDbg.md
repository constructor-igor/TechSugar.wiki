**WinDbg**
- [WinDbg Superpowers for .NET Developers — Sasha Goldshtein](https://www.youtube.com/watch?v=8t1aTbnZ2CE)
- [Good tutorial for WinDbg?](https://stackoverflow.com/questions/4946685/good-tutorial-for-windbg)
- [Поиск неисправностей с помощью WinDbg, Sos и Sosex](https://github.com/constructor-igor/TechSugar/issues/322)
- [WinDbg Superpowers for .NET Developers — Sasha Goldshtein](https://github.com/constructor-igor/TechSugar/issues/316)
- [.NET Debugging Demos Lab 3: Memory](https://blogs.msdn.microsoft.com/tess/2008/02/15/net-debugging-demos-lab-3-memory/)

**Tips**
* load extension for .NET
```
.load C:\Windows\Microsoft.NET\Framework64\v4.0.30319\sos.dll
.load C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319\sos.dll
```
* dump managed stack for all threads :  ```~*e!clrstack```

```
!dumpheap -stat
```

from https://blogs.msdn.microsoft.com/junfeng/2007/07/05/break-on-exception-in-windows-debugger/
```
To break on the unknown exception, we can use "sxe e0434352".
To remove the break point, use "sxd e0434352"
```