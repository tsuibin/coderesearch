# coderesearch

教学代码归档库：Linux 系统编程、C/C++ 基础、数据结构与算法、数据库、Qt GUI、网络编程、嵌入式与交叉编译的示例集合。

按知识点分目录存放，单文件示例偏多，目标是“一个知识点一份可运行的最小样例”，可作为课程配套代码与速查手册使用。

## 课程模块映射

对应 `Class.txt` 中的教学大纲，各模块与仓库目录大致对应关系如下：

| 模块 | 内容 | 主要目录 / 文件 |
| --- | --- | --- |
| Linux 基础 | 操作系统基础、Shell | `shell/`, `system/`, `sys/` |
| Bash 编程 | 高级脚本编程 | `shell/`, `cleanout.sh`, `cpp.sh` |
| Linux C/C++ | 软件工程、项目管理 | 根目录零散 `.c` / `.cc` / `.cpp`、`makefile/`, `Makefile` |
| 设计模式 | 创建型 / 结构型 / 行为型 | `algorithm/`, `library/`, `base/` |
| Linux 高级编程 | 文件 IO、网络、目录、信号、管道、消息队列、多进程、多线程 | `file/`, `io/`, `dir/`, `dup/`, `signal/`, `process/`, `thread/`, `mulit-thread/`, `multithreading/`, `net-lab/`, `memory/` |
| 数据库 | SQLite（语法与 API）、MySQL（事务 / 存储过程 / 触发器） | `sqlite/`, `mysql/` |
| GUI 编程 | Qt 图形界面 | `qtapps/`, `ManaChat/`, `vs/` |
| 搜索引擎 | HTTP、XHTML、URL 搜索、网页评分 | `cgi/`, `php/`, `url.c`, `stringsearch.c`, `search/` |
| 交叉平台 | 交叉编译、ARM(s3c2440/s3c6410)、MIPS(龙芯/RMI)、bootloader、内核、根文件系统、移植 | `armboard/`, `drivers/`, `uboot-1.1.6_akae24xx/`, `framebuffer/`, `camera/` |

## 目录导航

### 语法与语言基础
- `pointer/` `ptrAndArray/` `strarrptr.c` `sarr.c` `array/`：指针与数组、字符串数组
- `struct/` `union/` `enum/` `typedef/` `define/` `const/` `static/` `extern/` `header/`：类型与声明
- `bit/` `volatile.c` `sizeofint.c` `__line__.c` `wchar_t.c` `testutf8file.c`：位运算、关键字与编码
- `for.c` `chu.c` `max.c` `memset.c` `itoa.c` `intdot.c` `dot.c` `changstr.c`：循环、格式化与字符串处理
- `cpp/` `c89/` `io.cpp` `cputime.cc` `gcc.c` `g++.c`：C++ 与编译器相关样例

### 系统编程
- `process/` `thread/` `mulit-thread/` `multithreading/`：进程、线程与并发
- `signal/`、管道相关样例、`dup/` `file/` `dir/` `io/` `memory/`：信号、文件描述符、目录与内存
- `filelocker.c` `cmp.c` `file.c` `argc.c` `getchar.c`：文件锁、参数与标准输入输出

### 网络与协议
- `net-lab/byteorder`：字节序与主机/网络字节序转换
- `net-lab/tcp-cs` `net-lab/udp-cs`：TCP / UDP 客户端-服务端模型
- `net-lab/epoll`：epoll 事件驱动
- `url.c` `searchchinese.c` `testutf8file.c`：URL 与中文检索

### 数据结构与算法
- `algorithm/` `search/` `stack/` `linkedList/` `popsamenumber/` `operation/`：排序、查找、栈、链表与常见题型

### 数据库
- `sqlite/`：SQLite 基础语法与 API 调用
- `mysql/`：MySQL 事务、存储过程、触发器

### GUI / 应用
- `qtapps/`：Qt 示例集合，含 `ManaChat`、`Mp3Player`、`akaplayer`、`udp_image`、`querymodel`、`masterdetail`、`testdb`，以及 `qtpro.txt`、`cross.txt` 等工程说明
- `ManaChat/`：局域网即时聊天程序，分 `ManaChatClient` / `ManaChatServer` 两侧
- `Tetrix/`：俄罗斯方块
- `php/` `cgi/`：Web 端示例
- `student/` `exam/` `yszb/` `nf/` `uc/` `train.c`：课堂练习与考试题解

### 嵌入式与交叉编译
- `armboard/`：ARM 开发板相关（s3c2440 / s3c6410）
- `drivers/kernelp` `drivers/serial`：内核模块与串口驱动
- `uboot-1.1.6_akae24xx/`：亚嵌 2440 平台的 U-Boot 1.1.6
- `framebuffer/` `camera/`：帧缓冲与摄像头
- `matlab/` `computer_vision/`：算法验证与视觉实验

## 构建方式

根目录 `Makefile` 汇总了各模块的编译规则，具体 target 以文件内容为准；单文件示例通常可直接编译：

```bash
gcc -o demo demo.c -Wall -O2      # 单个 .c 示例
g++ -o demo demo.cpp -std=c++11   # 单个 .cpp 示例
make                              # 走根目录 Makefile 批量构建
```

Qt 工程使用 `.pro` 文件，为 Qt4/Qt5 时期写法，较老版本环境更合适：

```bash
qmake ManaChat.pro && make
```

嵌入式部分需要对应交叉工具链，例如：

```bash
arm-linux-gcc -o app app.c        # ARM 平台
mips-linux-gnu-gcc -o app app.c   # MIPS / 龙芯平台
```

## 仓库状态说明

- 创建于 2015 年，最后一次提交在 2020 年 8 月，代码风格以 C89/C99 与早期 Qt 为主
- 多数示例是教学演示，未做错误处理与工程化封装，不建议直接用于生产
- 原仓库未提供 README 与构建产物说明，本文档为后补
- 根目录存在少量临时文件（如 `testutf8file.c~`、`itoa.c` 为空文件），可择机清理

## 后续整理建议

1. 把根目录散落的单文件示例归入对应模块目录（`base/`、`string/`、`io/` 等），根目录只保留 `Makefile`、`License`、`README.md`
2. 补齐 `Class.txt` 与目录的双向索引，便于按课程顺序查找样例
3. 为嵌入式、Qt 部分补充环境版本说明（工具链版本、Qt 版本、板卡型号）
4. 清理空文件、备份文件与符号链接残留
