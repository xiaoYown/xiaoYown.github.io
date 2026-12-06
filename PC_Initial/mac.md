# 记录 MacOS 初始配置

## 系统应用配置

- 访达: 根据喜好配置
- 系统: 窗口打开方式, 首选标签页
- 程序坞: 修改大小(columns: 10, rows: 7)

```sh
# 修改程序坞图标排列
defaults write com.apple.dock springboard-columns -int 10
defaults write com.apple.dock springboard-rows -int 7
killall Dock
```

## 实用软件列表

- macsfancontrol
- Maccy
- Snipaste
- Clash (https://github.com/kachetong1314/ninja)
- OmniDiskSweeper
- superwhisper

## 开发软件列表

- uv
- git
- podman
- chrome
- SwitchHosts
- Hoppscotch
- Proxyman
- DBX
- medis

## IDE

- vscode

## Ternimal

- cmux
- zsh(主题: ys)
- Termix
- hexhub

## 外置启动盘

- 稳定性方案与事故记录: [mac-external-boot-disk.md](mac-external-boot-disk.md)
