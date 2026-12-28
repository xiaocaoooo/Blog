---
title: モへん获取 Root
published: 2026-11-1
description: "Mohen 获取 Root"
tags: ["技术"]
category: 技术
---

```bash
brew install macfuse openssl libusb
git clone https://github.com/bkerler/mtkclient
cd mtkclient
uv sync
sudo uv run python mtk.py printgpt --noreconnect --crash
// 关机 同时按下 Power && Volume Up && Volume Down 键
mkdir -p /Users/xiaocaoooo/mtk_backup
sudo uv run python mtk.py r nvram   /Users/xiaocaoooo/mtk_backup/nvram.bin
sudo uv run python mtk.py r nvdata  /Users/xiaocaoooo/mtk_backup/nvdata.bin
sudo uv run python mtk.py r nvcfg   /Users/xiaocaoooo/mtk_backup/nvcfg.bin
sudo uv run python mtk.py r seccfg  /Users/xiaocaoooo/mtk_backup/seccfg.bin
sudo uv run python mtk.py r proinfo /Users/xiaocaoooo/mtk_backup/proinfo.bin
sudo uv run python mtk.py r frp     /Users/xiaocaoooo/mtk_backup/frp.bin
sudo uv run python mtk.py r boot_a          /Users/xiaocaoooo/mtk_backup/boot_a.img
sudo uv run python mtk.py r init_boot_a     /Users/xiaocaoooo/mtk_backup/init_boot_a.img
sudo uv run python mtk.py r vbmeta_a        /Users/xiaocaoooo/mtk_backup/vbmeta_a.img
sudo uv run python mtk.py r vbmeta_system_a /Users/xiaocaoooo/mtk_backup/vbmeta_system_a.img
sudo uv run python mtk.py r vbmeta_vendor_a /Users/xiaocaoooo/mtk_backup/vbmeta_vendor_a.img
sudo uv run python mtk.py r lk_a            /Users/xiaocaoooo/mtk_backup/lk_a.bin
sudo uv run python mtk.py r dtbo_a          /Users/xiaocaoooo/mtk_backup/dtbo_a.img
sudo uv run python mtk.py r md1img_a        /Users/xiaocaoooo/mtk_backup/md1img_a.img
sudo uv run python mtk.py r spmfw_a         /Users/xiaocaoooo/mtk_backup/spmfw_a.img
sudo uv run python mtk.py r scp_a           /Users/xiaocaoooo/mtk_backup/scp_a.img
sudo uv run python mtk.py r sspm_a          /Users/xiaocaoooo/mtk_backup/sspm_a.img
sudo uv run python mtk.py r gz_a            /Users/xiaocaoooo/mtk_backup/gz_a.img
sudo uv run python mtk.py r tee_a           /Users/xiaocaoooo/mtk_backup/tee_a.img
sudo uv run python mtk.py r boot_b          /Users/xiaocaoooo/mtk_backup/boot_b.img
sudo uv run python mtk.py r init_boot_b     /Users/xiaocaoooo/mtk_backup/init_boot_b.img
sudo uv run python mtk.py r vbmeta_b        /Users/xiaocaoooo/mtk_backup/vbmeta_b.img
sudo uv run python mtk.py r vbmeta_system_b /Users/xiaocaoooo/mtk_backup/vbmeta_system_b.img
sudo uv run python mtk.py r vbmeta_vendor_b /Users/xiaocaoooo/mtk_backup/vbmeta_vendor_b.img
sudo uv run python mtk.py r lk_b            /Users/xiaocaoooo/mtk_backup/lk_b.bin
sudo uv run python mtk.py r dtbo_b          /Users/xiaocaoooo/mtk_backup/dtbo_b.img
sudo uv run python mtk.py r md1img_b        /Users/xiaocaoooo/mtk_backup/md1img_b.img
sudo uv run python mtk.py r spmfw_b         /Users/xiaocaoooo/mtk_backup/spmfw_b.img
sudo uv run python mtk.py r scp_b           /Users/xiaocaoooo/mtk_backup/scp_b.img
sudo uv run python mtk.py r sspm_b          /Users/xiaocaoooo/mtk_backup/sspm_b.img
sudo uv run python mtk.py r gz_b            /Users/xiaocaoooo/mtk_backup/gz_b.img
sudo uv run python mtk.py r tee_b           /Users/xiaocaoooo/mtk_backup/tee_b.img
sudo uv run python mtk.py r misc        /Users/xiaocaoooo/mtk_backup/misc.bin
sudo uv run python mtk.py r para        /Users/xiaocaoooo/mtk_backup/para.bin
sudo uv run python mtk.py r expdb       /Users/xiaocaoooo/mtk_backup/expdb.bin
sudo uv run python mtk.py r md_udc      /Users/xiaocaoooo/mtk_backup/md_udc.bin
sudo uv run python mtk.py r metadata    /Users/xiaocaoooo/mtk_backup/metadata.bin
sudo uv run python mtk.py r protect1    /Users/xiaocaoooo/mtk_backup/protect1.bin
sudo uv run python mtk.py r protect2    /Users/xiaocaoooo/mtk_backup/protect2.bin
sudo uv run python mtk.py r sec1        /Users/xiaocaoooo/mtk_backup/sec1.bin
sudo uv run python mtk.py r boot_para   /Users/xiaocaoooo/mtk_backup/boot_para.bin
sudo uv run python mtk.py r logo        /Users/xiaocaoooo/mtk_backup/logo.bin
sudo uv run python mtk.py r otp         /Users/xiaocaoooo/mtk_backup/otp.bin
sudo uv run python mtk.py r flashinfo   /Users/xiaocaoooo/mtk_backup/flashinfo.bin
sudo uv run python mtk.py r super /Users/xiaocaoooo/mtk_backup/super.img
// sudo uv run python mtk.py r userdata /Users/xiaocaoooo/mtk_backup/userdata.img
ls -lh /Users/xiaocaoooo/mtk_backup/
sudo uv run python mtk.py da seccfg unlock --preloader preloader_ce7_camon_16.bin
// 关机 同时按下 Power && Volume Down 键 过一会松开 Power 键 选择 FastBoot Mode
fastboot oem lks
fastboot getvar current-slot
// 使用 Magisk 修补 boot_a/b.img
sudo uv run python mtk.py da vbmeta 3 --preloader Loader/Preloader/preloader_ce7_camon_16.bin
sudo uv run python mtk.py w boot_a/b /Users/xiaocaoooo/M11-Pro-Patcher/boot_a/b.img --preloader Loader/Preloader/preloader_ce7_camon_16.bin
// 注：重启前需要拔出数据线
```
