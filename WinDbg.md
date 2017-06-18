**WinDbg**
- [WinDbg Superpowers for .NET Developers — Sasha Goldshtein](https://www.youtube.com/watch?v=8t1aTbnZ2CE)

**Tips**
* load extension for .NET
```
.load C:\Windows\Microsoft.NET\Framework64\v4.0.30319\sos.dll
.load C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319\sos.dll
```
* dump managed stack for all threads :  ```~*e!clrstack```