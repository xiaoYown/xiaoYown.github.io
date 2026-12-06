vim ~/.zshrc

```sh
" ==========================================
" 基础安全与兼容性配置
" ==========================================
set modelines=0                 " 禁用 modelines 防止安全漏洞 (CVE-2007-2438)
set nocompatible                " 启用 Vim 现代特性，不与传统 Vi 兼容
set backspace=2                 " 允许退格键正常删除缩进、换行符和插入前字符

" 编辑 crontab 或系统密码文件时不生成备份
au BufWrite /private/tmp/crontab.* set nowritebackup nobackup
au BufWrite /private/etc/pw.* set nowritebackup nobackup

" 跳过系统默认配置（保留你原有的加载逻辑）
let skip_defaults_vim=1

" ==========================================
" 界面与高亮优化
" ==========================================
syntax on                       " 开启语法高亮
set number                      " 稳定显示行号（替代原有的 set nu! 切换逻辑）

" 1. 当前行高亮优化：保留加粗与下划线，改用深灰背景 (236) 避免吞掉光标
set cursorline
hi CursorLine cterm=bold,underline ctermbg=236 ctermfg=NONE

" 2. 注释颜色优化：将默认刺眼的深蓝色改为柔和的浅灰色 (244) 并斜体显示
hi Comment ctermfg=244 cterm=italic

" 3. 光标形状与颜色增强（适配 macOS Terminal / iTerm2）
" 插入模式变竖线，普通模式变方块，并强制指定亮黄色光标提高辨识度
let &t_SI = "\e[6 q\e]12;#FFD700\x7"
let &t_EI = "\e[2 q\e]12;#FFD700\x7"
```
