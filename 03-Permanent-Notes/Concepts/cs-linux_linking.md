---
type: permanent
subtype: concept
source: web
status: 🟢成熟
created: 2026-12-07
tags: [Linux, GCC, ELF, 静态链接, 动态链接]
domain: [计算机系统, 系统编程]
related-concepts: [符号解析, 应用二进制接口]
---

# Linux 编译与链接：从目标文件到运行时找库

为什么 `gcc main.o -L./lib -lanswer -o app` 成功，运行 `./app` 却提示找不到共享库？两次查找使用不同的信息。构建时，链接器在 `./lib` 中找到库，把程序依赖的库名写进可执行文件。启动时，动态加载器读取这个名字，按自己的规则找文件。单独使用 `-L./lib` 不会把这个目录写成运行时搜索路径。以下以 Linux ELF、本机 GCC、GNU ld 和 glibc 为例。[GNU ld 选项](https://sourceware.org/binutils/docs/ld/Options.html) · [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)

## 从函数声明到函数实现

假设 `main.c` 包含 `answer.h`，并调用其中声明的 `answer()`。编译器读到声明就知道如何生成调用指令，此时函数的实现可以位于另一个文件中。后续怎样取得实现，取决于交给链接器的文件。

| 文件 | 怎样生成 | 调用方如何使用 |
| --- | --- | --- |
| `main.o`、`answer.o`（可重定位目标文件） | `gcc -c` 将各个源文件分别编译、汇编 | `main.o` 可以保留对 `answer` 的未定义引用。直接链接两个目标文件时，链接器用 `answer.o` 中的定义解析该引用。 |
| `libanswer.a`（静态库） | `ar rcs` 把一个或多个目标文件归档并建立符号索引 | 链接器按当前未解析的符号抽取需要的**成员目标文件**。相应实现进入输出文件，此后运行程序无需再提供这个 `.a`。 |
| `libanswer.so`（共享库） | 通常先用 `-fPIC` 编译出位置无关的目标代码，再用 `gcc -shared` 链接 | 构建时，链接器检查共享库提供的符号并记录所需依赖。启动时，加载器找到相应共享库，映射到进程中供程序调用。 |

因此，更新静态库后，需要重新链接应用才能采用新实现。更新共享库后，新启动的应用可以加载新版，前提是库名仍能解析，且新版保持调用方依赖的二进制接口兼容。[GNU ar 手册](https://sourceware.org/binutils/docs/binutils/ar.html) · [GCC 链接选项](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) · [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)

## 按阶段选择搜索路径

| 使用者与时机 | 参数或变量 | 查找对象 |
| --- | --- | --- |
| Shell 启动外部命令 | `PATH` | 输入 `gcc` 时，Shell 据此定位可执行文件。写成 `./app` 就已给出路径。 |
| 预处理器处理 `#include` | `-I./include` | 在附加目录里找头文件。对 `#include "answer.h"`，先找包含这条指令的文件所在目录。 |
| 链接器处理库名 | `-L./lib -lanswer` | `-L` 给目录，`-l` 给库名。默认动态链接模式下，GNU ld 在每个候选目录中先试 `libanswer.so`，再试 `libanswer.a`。显式传入 `./lib/libanswer.a` 可以选定归档。 |
| GCC 驱动链接 | `LIBRARY_PATH` | 为 `-l` 增加候选目录，静态库和共享库都适用。命令行的 `-L` 目录优先。 |
| glibc 加载器解析共享库依赖 | `LD_LIBRARY_PATH`、ELF 中的 `RUNPATH` 等 | 查找程序启动所需的共享库。例如 `LD_LIBRARY_PATH="$PWD/lib" ./app` 让这一次启动使用项目的库目录。 |

构建命令中还要区分**目录顺序**和**输入文件顺序**。多个 `-L` 目录从左到右搜索。对普通静态归档，GNU ld 扫描到该归档时才处理此前出现的未解析引用，因此将调用方放在前面，如 `gcc main.o ./lib/libanswer.a -o app`。顺序写反时，即使库文件存在，也可能出现 `undefined reference`。[GCC 目录搜索](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html) · [GCC 环境变量](https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html) · [GNU ld 选项](https://sourceware.org/binutils/docs/ld/Options.html)

## 同一个函数，两种链接结果

在一个空目录中建立 `include/` 和 `lib/`，按注释将以下内容分别保存到三个文件。示例使用 Linux shell 和 GNU 工具链。

```c
/* include/answer.h */
int answer(void);

/* answer.c */
#include "answer.h"
int answer(void) { return 42; }

/* main.c */
#include <stdio.h>
#include "answer.h"
int main(void) {
    printf("%d\n", answer());
    return 0;
}
```

```sh
gcc -I./include -c main.c -o main.o
gcc -I./include -fPIC -c answer.c -o answer.o

ar rcs lib/libanswer.a answer.o
gcc main.o ./lib/libanswer.a -o app_archive

gcc -shared -Wl,-soname,libanswer.so.1 -o lib/libanswer.so.1.0 answer.o
ln -s libanswer.so.1.0 lib/libanswer.so.1
ln -s libanswer.so.1 lib/libanswer.so
gcc main.o -L./lib -lanswer -o app_shared

./app_archive
LD_LIBRARY_PATH="$PWD/lib" ./app_shared
```

两次运行的预期输出均为 `42`。用 `readelf -d ./app_shared` 查看动态段，预期有一项 `NEEDED` 为 `libanswer.so.1`。这里出现了三个名字：链接器按 `-lanswer` 找到 **`libanswer.so`**；库内部声明的 **`libanswer.so.1`** 称为 SONAME，调用方将它记为运行时依赖；符号链接最终指向实际文件 **`libanswer.so.1.0`**。用同一命令检查 `app_archive`，其中不会有 `libanswer.so.1` 条目，但仍可能有 `libc.so.6` 等其他共享库依赖。[GNU ld 的 SONAME 选项](https://sourceware.org/binutils/docs/ld/Options.html) · [ldconfig(8) 的命名约定](https://man7.org/linux/man-pages/man8/ldconfig.8.html)

如果希望将程序和 `lib/` 一起移动，可以在链接时把二者的相对位置写进可执行文件：

```sh
gcc main.o -L./lib -lanswer -Wl,--enable-new-dtags,-rpath,'$ORIGIN/lib' -o app_bundle
readelf -d ./app_bundle
./app_bundle
```

预期动态段含有 `RUNPATH` 值 `$ORIGIN/lib`。单引号保留字面量 `$ORIGIN`，由加载器在启动时将它展开为可执行文件所在目录。因此即使从另一个工作目录启动，程序仍能按原有布局找到库。[ld.so(8) 的动态字符串展开规则](https://man7.org/linux/man-pages/man8/ld.so.8.html)

## 从报错定位阶段

| 现象 | 先检查什么 |
| --- | --- |
| 编译时报 `answer.h: No such file or directory` | 核对头文件名和 `-I` 指向的目录。 |
| 链接时报 `cannot find -lanswer` | 查看 `-L` 目录中是否有可用的链接名 `libanswer.so` 或归档 `libanswer.a`。系统中可能只有运行时用的 `libanswer.so.1`。 |
| 链接时报 `undefined reference to answer` | 检查实现是否参与链接、静态库是否放在调用方之后。可用 `nm lib/libanswer.a` 或 `nm -D lib/libanswer.so` 查找符号定义。 |
| 启动时报 `error while loading shared libraries` | 先读错误中的库名，再用 `readelf -d ./app_shared` 检查直接依赖和搜索路径。对自己构建的程序，`ldd ./app_shared` 可显示当前环境下库解析到的路径及缺失项。 |

对于**不含斜杠的依赖名**，glibc 通常依次查找适用的旧式 `DT_RPATH`（无 `DT_RUNPATH` 时）、`LD_LIBRARY_PATH`、请求方的 `DT_RUNPATH`、`/etc/ld.so.cache` 及架构对应的默认目录。安全执行模式会忽略 `LD_LIBRARY_PATH`。`RUNPATH` 只用于当前对象的直接依赖；若 `libanswer.so.1` 还依赖另一个私有库，需要为那一层提供可用路径。系统级的 `ldconfig` 根据配置目录和受信目录维护缓存，示例中的项目私有目录无需注册到系统缓存。[ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html) · [ldconfig(8)](https://man7.org/linux/man-pages/man8/ldconfig.8.html)

## 知识关联与原始材料

- [[符号解析]]解释了为什么 `main.o` 中可以暂时缺少 `answer` 的定义，以及输入文件的顺序如何影响静态库成员的抽取。
- [[应用二进制接口]]（ABI）决定了已编译的调用方能否继续使用升级后的共享库。加载器找到相同 SONAME 的文件后，调用约定和数据布局仍需兼容。
- 原始材料由 Vincent乐 提供，自学气象人发布。页面注明原始发表日期为 2022-12-22，腾讯云开发者社区发布于 2023-01-13。[《【一站式解惑】Linux中.a、.so和.o文件以及-I，-L，LIBRARY_PATH，LD_LIBRARY_PATH等》](https://cloud.tencent.com/developer/article/2209440)
