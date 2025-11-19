# **安装系统**
## [准备安装介质]
- 下载ISO：https://archlinux.org/download/
- 使用Rufus/Ventoy制作启动盘
## [连接网络]
```bash
iwctl
station wlan0 get-networks
station wlan0 connect 网络名称
密码
exit
ping archlinux.org
```
## [启动到Live环境]
```bash
timedatectl set-ntp true #同步时间
```
## [使用archinstall自动化安装]
```bash
archinstall  #省略自动安装
```
## [磁盘分区]
```bash
fdisk -l
lsblk 
cfdisk /dev/nvme0n1
```

- /dev/nvme0n1p1  1G efi
- /dev/nvme0n1p2  34G swap
- /dev/nvme0n1p3  902G /

```bash
mkfs.fat -F 32 /dev/nvme0n1p1
mkswap /dev/nvme0n1p2
mkfs.ext4 /dev/nvme0n1p3
mount /dev/nvme0n1p3 /mnt
swapon /dev/nvme0n1p2
mount --mkdir /dev/nvme0n1p1 /mnt/boot
```
## [换国内源]
```bash
vim /etc/pacman.d/mirrorlist
```
```plaintext
# 中国科学技术大学镜像源
Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch
# 清华大学镜像源
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
# 阿里云镜像源
Server = https://mirrors.aliyun.com/archlinux/$repo/os/$arch
```
## [安装基本包]
```bash
pacman -Sy
pacstrap -K /mnt base linux linux-firmware vim networkmanager base-devel openssh
```
## [配置系统]
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```
## [切换系统]
```bash
arch-chroot /mnt
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime   #换时区
hwclock --systohc  #同步一下硬件时间
date #查看一下
```
## [本地化]
```bash
vim /etc/locale.gen
```
en_US.UTF-8 UTF-8
zh_CN.UTF-8 UTF-8
```bash
locale-gen
vim /etc/locale.conf
```
```
LANG=en_US.UTF-8  
```
```bash
vim /etc/hostname
```
- arch  #取个名字
```bash
passwd #设置root密码
useradd -m aaa #设置一个个人用户
passwd aaa #设置个人密码
vim /etc/sudoers #个人用加上sudo权限
```
```
aaa ALL=(ALL:ALL) ALL
```
## [设置开机启动]
```bash
systemctl enable NetworkManager
systemctl enable sshd
```
## [安装grub]
```bash
pacman -S grub efibootmgr
ls
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg 
exit #推出系统
umount -R /mnt #释放挂载
reboot  #完成安装拔掉U盘
```

# **安装桌面和美化**
## [gnome安装]
```bash
sudo pacman -S gnome-desktop gdm ghostty gnome-control-center gnome-software flatpak
sudo systemctl enable gdm
reboot #可以进入gnome桌面了
```
## [软件源]
```bash
sudo flatpak remote-modify flathub --url=https://mirrors.ustc.edu.cn/flathub
sudo pacman -Syu
sudo vim /etc/pacman.conf #添加非官方源
```
```
[archlinuxcn]
SigLevel = Optional TrustedOnly
清华源
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
中科大源
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
阿里源
Server = https://mirrors.aliyun.com/archlinuxcn/$arch
```
- 导入 archlinuxcn key
```bash
sudo pacman -Sy archlinuxcn-keyring
```
- 安装yay  base-devel
```bash
sudo pacman -Sy yay base-devel
```
## [启用应用商店]
```bash
sudo pacman -S packagekit-qt6 packagekit appstream-qt appstream
yay -Syu pamac-aur
```
## [中文环境配置]
- 安装中文字体
```bash
sudo pacman -S noto-fonts-cjk
```
## [额外依赖]
- 首先安装 NVIDIA  CUDA 官方驱动 添加环境变量（不建议使用 nouveau）：
```bash
sudo pacman -S nvidia nvidia-utils nvidia-settings
sudo pacman -S cuda cudnn
sudo mkdir -p /etc/environment.d
vim /etc/environment.d/dcuda.conf
```
```
PATH=/opt/cuda/bin:$PATH
LD_LIBRARY_PATH=/opt/cuda/lib64:$LD_LIBRARY_PATH
```
- 配置本地化
```bash
sudo vim /etc/locale.gen
# 取消注释：
en_US.UTF-8 UTF-8
zh_CN.UTF-8 UTF-8
sudo locale-gen
```
- Settings Language->简体中文 要重启
```bash
nvidia-smi
nvcc --version  
```

## [安装输入法]
```bash
sudo pacman -S fcitx5-im fcitx5-chinese-addons fcitx5-rime
```
添加环境变量：
```bash
echo 'GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx' | sudo tee -a /etc/environment
```
-  重启后通过GNOME设置添加中文输入法
## [美化]
```bash
sudo pacman -S gnome-browser-connector gnome-tweaks
sudo pacman -S cpio
```
```
Dash to Panel
input Method Panel
Lunar Calendar 农历
Dash2Dock Animated
```
- 下载农历插件包
```
./install.sh
```
# **完善其他配置**
## [bashrc]
```bash
sudo vim ~/.bashrc
```
```
# 1. 彩色提示符（清晰分层）
PS1="\[\033[32m\]\u@\h \[\033[34m\]\w \[\033[33m\]\$ \[\033[0m\]"

# 2. 命令语法高亮
if [ -f /usr/share/bash-syntax-highlighting/bash-syntax-highlighting.sh ]; then
    source /usr/share/bash-syntax-highlighting/bash-syntax-highlighting.sh
fi

# 3. 增强版自动补全
if [ -f /usr/share/bash-completion/bash_completion ]; then
    source /usr/share/bash-completion/bash_completion
fi

# 4. 彩色文件列表
alias ls='ls --color=auto'
alias ll='ls -l --color=auto'
alias la='ls -la --color=auto'

# 5. 历史命令优化
HISTSIZE=10000
HISTFILESIZE=20000
HISTCONTROL=ignoreboth  # 忽略重复和空格开头的命令
shopt -s histappend      # 退出时追加历史，不覆盖

# 6. 终端交互优化
shopt -s checkwinsize    # 自动调整终端大小
set -o vi                # 支持 Vi 快捷键（按 Esc 进入命令模式）
# 确保 Ctrl + L 绑定到清屏（默认已生效，这里强制指定）
bind '"\C-l": clear-screen'
```
## [终端美化]
```bash
sudo pacman -S ttf-jetbrains-mono-nerd
sudo pacman -S zsh
chsh -s /usr/bin/zsh
```
## [wezterm终端]
```bash
sudo pacman -S wezterm
sudo pacman -S nautilus-python  #可以右击此处打开
mkdir -p ~/.config/wezterm
vim ~/.config/wezterm/wezterm.lua
```
```
local wezterm = require("wezterm")

-- 基础配置
local config = {
  -- 通用设置
  check_for_updates = false,        -- 关闭更新检查（Arch 建议通过包管理器更新）
  window_close_confirmation = "NeverPrompt",  -- 关闭窗口不提示
  term = "wezterm",                -- 终端类型，兼容多数程序

  -- 字体设置（适配 Linux，支持中文）
  font = wezterm.font_with_fallback({
    { family = "JetBrains Mono", weight = "Regular" },  -- 等宽编程字体
    { family = "Noto Sans Mono CJK SC", weight = "Regular" },  -- 开源中文字体
  }),
  font_size = 14,                   -- 适合 GNOME 桌面的字体大小
  line_height = 1.05,               -- 轻微增加行高，提升可读性
  harfbuzz_features = { "calt=1", "liga=1" },  -- 启用字体连字

  -- 颜色方案（保留美观且适配 GNOME 的深色主题）
  color_scheme = "Catppuccin Mocha",

  -- 窗口设置（适配 GNOME 窗口管理）
  initial_cols = 120,               -- 初始宽度
  initial_rows = 30,                -- 初始高度
  window_padding = {                -- 窗口内边距，避免内容贴边
    left = 8,
    right = 8,
    top = 8,
    bottom = 8,
  },
  window_background_opacity = 0.95, -- 轻微透明，与 GNOME 桌面融合
  enable_wayland = true,            -- 启用 Wayland 支持（GNOME 优先用 Wayland）
  window_decorations = "RESIZE",    -- 保留窗口边框，支持 GNOME 窗口操作

  -- 标签栏设置
  enable_tab_bar = true,            -- 启用标签栏
  hide_tab_bar_if_only_one_tab = true,  -- 单标签时自动隐藏
  use_fancy_tab_bar = false,        -- 简约标签栏，适配 GNOME 风格
  tab_bar_at_bottom = false,        -- 标签栏在顶部（符合 GNOME 习惯）

  -- 光标设置
  default_cursor_style = "BlinkingBar",  -- 闪烁竖线光标，类似多数终端
  cursor_blink_rate = 500,          -- 光标闪烁频率（毫秒）

  -- 滚动设置
  scrollback_lines = 10000,         -- 保留 10000 行滚动历史
  enable_scroll_bar = false,        -- 不显示滚动条（用快捷键滚动）
}

return config

```
- 安装依赖（如果缺少字体）：
```bash
sudo pacman -S ttf-jetbrains-mono
sudo pacman -S noto-fonts-cjk
```
## [vim]
wget -P ~/.vim/autoload/ https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
" 开始定义插件
call plug#begin()

" Nord 配色方案
Plug 'https://github.com/enml/nord-vim.git'

" 高亮光标下的单词
Plug 'https://github.com/itchyny/vim-cursorword.git'

" 用于对齐文本的插件
Plug 'godlygeek/tabular'

" Markdown 语法高亮和功能增强
Plug 'preservim/vim-markdown'

" Rust 语言支持
Plug 'rust-lang/rust.vim'

" 自定义启动界面
Plug 'mhinz/vim-startify'

" 状态栏美化
Plug 'vim-airline/vim-airline'

" 文件树浏览器
Plug 'preservim/nerdtree'

" NERDTree 语法高亮
Plug 'tiagofumo/vim-nerdtree-syntax-highlight'

" 模糊查找器
Plug 'Yggdroot/LeaderF', { 'do': ':LeaderfInstallCExtension' }

" 为 Vim 添加图标支持
Plug 'ryanoasis/vim-devicons'

" 改进的搜索高亮
Plug 'junegunn/vim-slash'

" 结束插件定义
call plug#end()

" 使用 Nord 配色方案（当前被注释掉）
" colorscheme nord

" 显示行号
set number

" 关闭错误提示音
set noerrorbells

" 不与 Vi 兼容（启用 Vim 特性）
set nocompatible

" 开启语法高亮
syntax on

" 显示当前模式
set showmode

" 显示输入的命令
set showcmd

" 启用鼠标支持
set mouse=a

" 设置终端颜色数为 256
set t_Co=256

" 自动切换工作目录为当前文件所在目录
set autochdir

" 根据文件类型设置缩进
filetype indent on

" 启用自动缩进
set autoindent

" 设置制表符宽度为 2
set tabstop=2

" 设置缩进宽度为 4
set shiftwidth=4

" 将制表符转换为空格
set expandtab

" 设置软制表符宽度为 2
set softtabstop=2

" 显示相对行号
set relativenumber

" 高亮当前行
set cursorline

" 自动换行
set wrap

" 只在单词之间换行
set linebreak

" 设置自动换行的边距
set wrapmargin=2

" 设置光标上下的最小行数
set scrolloff=5

" 总是显示状态栏
set laststatus=2

" 显示光标位置
set ruler

" 高亮匹配的括号
set showmatch

" 高亮搜索结果
set hlsearch

" 增量搜索
set incsearch

" 搜索时忽略大小写
set ignorecase

" 智能大小写搜索
set smartcase

" 当文件在外部被修改时，自动重新读取
set autoread

" 设置不可见字符的显示方式
set listchars=tab:»·,trail:·

" 显示不可见字符
set list

" 命令行自动补全
set wildmenu

" 设置命令行自动补全的方式
set wildmode=longest:list,full

" 设置 leader 键为空格
let mapleader = " "   

" 映射 leader+n 为切换 NERDTree
map <leader>n :NERDTreeToggle<CR>

" Python 文件按 F5 运行
autocmd FileType python nnoremap <buffer> <F5> :w<CR>:!python %<CR>

" C++ 文件按 F5 编译并运行
autocmd FileType cpp nnoremap <buffer> <F5> :w<CR>:!g++ % -o %:r && ./%:r<CR>
```
## [vscodium]
```
插件：
导出有导航文件：Markdown Preview Enhanced  设置：Enable Script Execution
可以导出思维导航：Markmap
Chinese
```
## [appimage没反应]
```bash
sudo pacman -S fuse2
```
## [微信没反应]
```bash
sudo ./wechat-x86_64.AppImage
sudo mkdir -p /run/user/0
chmod +x ./wechat-x86_64.AppImage
./wechat-x86_64.AppImage --appimage-extract-and-run
```
## [系统概述]
```bash
sudo pacman -S fastfetch
```
## [缩略图生成包]
```bash
sudo pacman -S ffmpegthumbnailer gst-libav
清除现有的缩略图缓存：
rm -rf ~/.cache/thumbnails/*
重启 GNOME 的文件管理器：
nautilus -q
```
## [创建挂载点]
```bash
sudo mkdir -p /mnt/档案 /mnt/视频 /mnt/图片 /mnt/存档 /mnt/音乐 /mnt/书籍 /mnt/虚拟
```
- 你需要安装 ntfs-3g 包来支持 NTFS 文件系统。在 Arch Linux 中运行：
```bash
sudo pacman -S ntfs-3g
```
- 修复和安装卷
```bash
sudo ntfsfix -d /dev/sda5
```
- 获取分区的UUID:
```bash
sudo blkid | grep ntfs
```
- 编辑 /etc/fstab 文件：
```bash
sudo vim /etc/fstab
```
- 在文件末尾添加以下行（请使用实际的UUID替换）：
```
UUID=A4385BA2385B7272 /mnt/档案 ntfs-3g defaults,nofail 0 0
UUID=EA6E71826E7147F9 /mnt/视频 ntfs-3g defaults,nofail 0 0
UUID=7CE67CE1E67C9CD8 /mnt/图片 ntfs-3g defaults,nofail 0 0
UUID=96A6852DA6850EC5 /mnt/存档 ntfs-3g defaults,nofail 0 0
UUID=78848DA3848D650A /mnt/音乐 ntfs-3g defaults,nofail 0 0
UUID=2298E54498E516D7 /mnt/书籍 ntfs-3g defaults,nofail 0 0
UUID=86A89F10A89EFE3D /mnt/虚拟 ntfs-3g defaults,nofail 0 0
```
- 挂载所有新添加的分区：
```bash
sudo mount -a
```
- 验证挂载是否成功：
```bash
mount | grep '/mnt'
df -h | grep '/mnt'
```
```
检查每个挂载点的内容：
ls -l /mnt/档案
ls -l /mnt/视频
ls -l /mnt/图片
ls -l /mnt/存档
ls -l /mnt/音乐
ls -l /mnt/书籍
ls -l /mnt/虚拟
如果一切正常，重启系统以确保设置在重启后
```
# **软件推荐安装**
## [推荐安装]
```bash
sudo pacman -S firefox 
sudo pacman -S thunderbird
sudo pacman -S wezterm
sudo pacman -S gvim
sudo pacman -S code
sudo pacman -S obs-studio
yay -S nomacs
yay -S smplayer
```
- 开启32源才能安装steam
```bash
sudo vim /etc/pacman.conf
```
```txt
[multilib]
Include = /etc/pacman.d/mirrorlist
```
```bash
sudo pacman -S steam
```
## [ComfyUI]
```
(https://github.com/comfyanonymous/ComfyUI)
sudo pacman -Syu
安装必要的依赖：
sudo pacman -S python python-pip git
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
python -m venv ComfyUI
source ComfyUI/bin/activate.fish
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu124
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu124
pip install -r requirements.txt
python main.py
```
## [ollama]
```
(https://ollama.com/)
curl -fsSL https://ollama.com/install.sh | sh
ollama run llama3.2
ollama run qwen2.5
ollama run llama3:instruct
```
## [FFmpeg]
```
(https://ffmpeg.org/)
sudo pacman -S ffmpeg
```
## [whisper]
```
(https://github.com/openai/whisper)
python -m venv whisper
source whisper/bin/activate.fish
pip install openai-whisper
```
## [Auto-editor] 
```  
(https://github.com/WyattBlue/auto-editor)
pip install auto-editor
auto-editor "输入视频路径.mp4" --output "输出视频名称.mp4"
auto-editor "输入视频路径.mp4" --export-shotcut "输出项目名称.mlt"
auto-editor "input.mp4" --edit silence --silence-threshold 0.02 --export-shotcut "output.mlt"
```
## [yt-dlp]
```
(https://github.com/yt-dlp/yt-dlp)
sudo pacman -S yt-dlp
yt-dlp --cookies-from-browser firefox "https://www.douyin.com/video/具体视频ID"
```
# **其他软件用AppImage版本**
## [其他推荐]
```bash
sudo pacman -S blender
sudo pacman -S godot
sudo pacman -S onlyoffice
```
## [AppImage]
| 一  | 二 | 三  |
|:---:|:---:| :---:|
| [Koodo-Reader](https://koodoreader.com/zh/download) | [krita](https://krita.org/zh-cn/download/)         | [MuseScore](https://musescore.org/zh-hans/download/musescore-x86_64.AppImage)    |
|   [shotcut](https://www.shotcut.org/download/)     |   [qq](https://im.qq.com/linuxqq/index.shtml)         |  [wechat](https://linux.weixin.qq.com/)      |
|[Motrix](https://motrix.app/zh-CN/download)         |[v2rayN](https://v2rayn.men/download.html)         |  [RawTherapee](https://rawtherapee.com/) |
|SMPlayer|VSCodium|LocalSend|
|lmms|LosslessCut|lx-music|
|AntiMicroX|audacity|FontForge|
|FreeCAD|eSearch|Cherry-Studio|
|Inkscape|siyuan|Tiled|





