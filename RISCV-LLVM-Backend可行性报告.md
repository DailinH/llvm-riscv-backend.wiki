# 综述
本项目是东南大学计算机科学与工程16级综合课程设计项目的一部分，我和@Vigilans同学负责编译器部分，采取前后端分离的开发方式。我负责的内容为LLVM bitcode -> RISCV Assembly，预计2020年1月中旬完成整个项目。在正式开始写后端之前，先尝试在linux系统下利用clang/llvm交叉编译至riscv指令。

# 实验环境
操作系统： Ubuntu 18.04.3 LTS

# 配置环境
```bash
$ sudo apt-get update
$ sudo apt-get -y dist-upgrade
$ sudo apt-get -y install \
>  binutils build-essential libtool texinfo \
>  gzip zip unzip patchutils curl git \
>  make cmake ninja-build automake bison flex gperf \
>  grep sed gawk python bc \
>  zlib1g-dev libexpat1-dev libmpc-dev \
>  libglib2.0-dev libfdt-dev libpixman-1-dev 
```
注意这里cmake的最低版本需要3.4.3[3].


###### 参考资料
[1] M. Pandey, S. Sarda. LLVM Cookbook  
[2] sifive/riscv-llvm, https://github.com/sifive/riscv-llvm  
[3] Building LLVM with CMake, https://llvm.org/docs/CMake.html