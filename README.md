# Tara 团队网页预览

固定预览地址：https://lhhttt-sudo.github.io/tara-preview/

首次发布需要在本仓库 Settings → Pages 中选择 Deploy from a branch、main、/(root)，然后保存。GitHub Pages 发布完成后，以上地址才会生效。

## 当前预览版本
- 协作候选版：candidate/tara-action-assets
- 来源提交：640ac4bd5808c8e5b2ed1d1bc6117ed9366f892b
- 发布文件：该版本构建完成的 dist/index.html，复制为本仓库根目录 index.html。
- 内容：15 张正式 Tara 技能卡；当前构建为默认原创素材分享版。
- 构建文件 Git blob：1e93d5e79fa3eb3659f876e7e7ecfefa71d244ae

## 更新方式
1. 在开发仓库选定要预览的版本，运行 node scripts/build-static.cjs。
2. 将生成的 dist/index.html 覆盖本仓库根目录的 index.html 并提交。
3. 同步修改本说明中的版本号，等待 Pages 发布完成。

本仓库 main 分支更新后，Pages 会重新部署，预览地址保持不变。开发仓库的新提交暂时不会自动同步到本仓库。

## 预览边界
本仓库及网页内容公开可读。请只发布团队确认用于公开分享的构建结果。
微信内访问、长按保存和朋友圈压缩后识码仍需要真机确认。
