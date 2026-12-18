# pearl-vk1.3

把 MT6895/MT6896 的 Mali r54p1（UK 1.38）GPU 栈搬到 **Redmi Note 12T Pro（pearl / MT6895）**：
HyperOS OS3.0.3.0（Android 15，vendor VNDK 31）、官方内核 5.10.236、KernelSU + 元模块 hybrid_mount。

```
GLES: ARM, Mali-G610 MC6, OpenGL ES 3.2 v1.r54p1-11eac0…
HWUI: Pipeline=Skia (Vulkan)
```

- 不改分区：用户态走 KernelSU 模块 overlay，内核模块在 post-fs-data 热替换；`rm -rf /data/adb/modules/r54gpu` + 重启即回原厂 r32p1
- 安装 / 验证 / 回滚：[`pearl/README.zh-CN.md`](pearl/README.zh-CN.md)
- 踩过的坑与原理：[`pearl/docs/PITFALLS.zh-CN.md`](pearl/docs/PITFALLS.zh-CN.md)、[`pearl/docs/PORTING.zh-CN.md`](pearl/docs/PORTING.zh-CN.md)
- 许可：[`LICENSES.md`](LICENSES.md)（`blobs/` 与 `firmware/` 是 ARM / MediaTek 专有二进制，不在开源许可范围内）
