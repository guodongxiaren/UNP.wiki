##注意事项
在生成了configure.scan并重命名为configure.ac之后，要进去修改该文件，在其中（不是最后）添加如下：
```
AM_INIT_AUTOMAKE
AH_TEMPLATE(CPU_VENDOR_OS)
AC_CANONICAL_HOST
AC_DEFINE_UNQUOTED(CPU_VENDOR_OS,"$host")
```
