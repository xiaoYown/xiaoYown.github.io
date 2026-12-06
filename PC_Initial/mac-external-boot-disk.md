# Mac mini 外置启动盘稳定性

> 设备: Mac mini M4 / ACASIS TBU405Pro (ASM4242 主控, TB3 40Gb/s) + 梵想 S790MAX 1TB
> 背景: 外置启动盘曾出现启动崩溃 / shutdown_stall, 详细排查记录见 `~/Downloads/Mac-mini-外置盘启动稳定性-解决方案.md`

## 主要解决方案

购买标准雷电 3 (Thunderbolt) 协议认证连接线, 替换盒子附送线:

- 认证 TB3/TB4 线, 长度 ≤ 0.8m (Apple TB4 Pro / CalDigit / Cable Matters 认证款)
- 直插机身后置 TB 口, 中间不过任何 hub / dock / 显示器
- 附送线是重灾区, 到手后优先换掉

## 次级方案 (换线后仍不稳再做)

按成本从低到高:

1. 降级 10G 链路验证 (零成本、可逆): 换插前面板 USB-C 口 (物理上只有 USB 10Gbps), 或换普通 USB 3.2 Gen2 线。验证: 系统报告 → Thunderbolt/USB4 栏设备消失、改在 USB 栏且速率 "Up to 10 Gb/s"
2. 刷盒子固件 (需 Windows PC): 邮件 support@acasis.com 索取 TBU405Pro (ASM4242) 固件包, 附购买凭证与当前版本 (67.1 / 1.45.0)。只在 Windows PC 上刷, 不要在 Mac 或虚拟机里刷; 刷前备份数据
3. 散热: S790MAX 是 PCIe4 高热盘, 确认盒内导热垫贴实"盘正面 ↔ 铝壳", 摆放通风 (过热降速/掉链在 USB4 盒上极常见)
4. 掐掉睡眠风险窗口: 外置启动盘最怕睡眠/唤醒时 TB 总线掉电重协商

   ```sh
   sudo pmset -a sleep 0 disksleep 0 standby 0 autopoweroff 0
   ```

   或 系统设置 → 节能: 打开"防止在显示器关闭时自动进入睡眠", 关掉"唤醒以供网络访问"和"尽可能使硬盘进入睡眠"

5. 终极方案: 系统装回内置 SSD (251GB 装系统绰绰有余), 外置盘纯做数据盘, 启动稳定性问题从根上消失; 或换 TB 认证盒 (OWC Express 1M2 / CalDigit / SanDisk Pro-Blade)

## 观察纪律

```sh
ls -lt /Library/Logs/DiagnosticReports/
```

- 换线/调整后持续一周, 每天看有无新增 `shutdown_stall` / `disk writes` 报告
- 卡死先等 2-3 分钟再强制断电 —— 强制关机会损坏 APFS 容器元数据, 这条最重要

## 磁盘操作注意

- 运行中的系统里, 任何终端 (含 sudo、完全磁盘访问) 对启动容器的修改一律被拒: `-69464 restricted by Sandbox`; 磁盘工具 GUI 有特权; 恢复模式终端无沙盒
- 扩容/建卷前系统会全量体检容器, 账本损坏 → `-69716`, 恢复模式也绕不过
- disk 编号随容器增删漂移, 操作前必须当场 `diskutil list` 核对, 严禁沿用旧编号

## 参考资料

- ACASIS 固件 (邮件索取): https://www.acasis.com/pages/firmware
- USB4 盒在 Apple Silicon 掉盘案例: https://forums.macrumors.com/threads/2455354
- TBU405 macOS 识别问题: https://www.reddit.com/r/Thunderbolt/comments/1omjxip/
