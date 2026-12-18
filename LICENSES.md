# 许可

## 脚本与文档（MIT）

```
pearl/
```

`pearl/scripts/`、`pearl/files/` 与 `pearl/docs/` 以 MIT 许可发布：

```
MIT License

Copyright (c) 2026 pearl-vk1.3 contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 固件与二进制（专有，不属于本仓库许可范围）

```
firmware/mali_csffw.bin   ARM Mali CSF 固件（ARM Ltd. 专有）
blobs/vendor/             Mali r54 用户态库（ARM Ltd. / MediaTek Inc. 专有）
blobs/vendor_dlkm/        Mali r54 内核模块（同上）
blobs/vendor_extra/       同上（libc++、libged、NDK 库）
```

这些是厂商的二进制固件与用户态库，**不是开源代码**，不适用本仓库的 MIT 许可。
收录目的仅为记录移植工作所需的配对版本。重新分发前请自行确认 ARM 与 MediaTek 的授权条款；
若只关心源码层面的改动，可以删除 `firmware/` 和 `blobs/` 目录。
