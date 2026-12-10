vim ~/.vimrc

```sh
" ==========================================
" 界面与高亮优化
" ==========================================
set t_Co=256                    " 强制开启 256 色支持
syntax on                       " 开启语法高亮
set number                      " 稳定显示行号

" 1. 当前行高亮：去掉 underline（避免遮挡普通模式的方块光标），仅保留柔和深灰底色
set cursorline
hi CursorLine cterm=NONE ctermbg=236 ctermfg=NONE

" 2. 注释颜色优化：柔和浅灰 + 斜体
hi Comment ctermfg=244 cterm=italic

" 3. 兼容更多终端（含 tmux / macOS Terminal）的光标控制序列
if exists('$TMUX')
    let &t_SI = "\<Esc>Ptmux;\<Esc>\e[6 q\<Esc>\\"
    let &t_EI = "\<Esc>Ptmux;\<Esc>\e[2 q\<Esc>\\"
else
    let &t_SI = "\e[6 q"
    let &t_EI = "\e[2 q"
endif

" 4. 解决进入 Vim 时普通模式光标未触发刷新的问题
autocmd VimEnter * silent !echo -ne "\e[2 q"
```
