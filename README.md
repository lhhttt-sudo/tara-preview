# Tara 团队网页预览

固定预览地址：https://lhhttt-sudo.github.io/tara-preview/

## 当前预览版本
- 基于 candidate/tara-action-assets 的 640ac4bd5808c8e5b2ed1d1bc6117ed9366f892b。
- 素材库更新提交：70418de2c7e265fe297b223a201f45e028de722a。
- 新增用户指定的 49 张表情包截图，保留原有 3 张图片，换图共 52 个选项。
- 15 张技能卡的数据、顺序和 ID 保持不变。
- 手机图库沿用三列网格；长图与图片文字完整显示，写信和回礼共用同一图库。
- 发布文件 Git blob：2f1bf9c987ffde278010bfcc2116135262e633b3。

当前网页包含用户明确同意用于公开预览的图片，仓库与前端内容公开可读。

## 更新方式
1. 在开发仓库选定要预览的版本，运行 node scripts/build-static.cjs。
2. 将生成的 dist/index.html 覆盖本仓库根目录的 index.html 并提交。
3. 同步修改本说明中的版本号，等待 Pages 发布完成。

本仓库 main 分支更新后，Pages 会重新部署，预览地址保持不变。开发仓库的新提交暂时不会自动同步到本仓库。
Pages 配置为 Deploy from a branch、main、/(root)。

## 验证
49 张新增图片已逐张验证选中、生成海报及独立接收端恢复；52 个图片 ID 唯一；回礼换图、相册上传、手机宽度布局及模拟微信保存弹层通过。
微信内访问、长按保存和朋友圈压缩后识码仍需要真机确认。

## 图解米白技能卡独立预览

新预览：https://lhhttt-sudo.github.io/tara-preview/skill-visuals/

该入口基于来信版 7678d2848ac21d3f87d96da5f5637b1878f6d72a，接入用户已确认的十五张主题卡。源码提交 3f4ed2eace553a8a6a5c1e15e82817cb13c15baf，私有仓库评审 PR #5。

页面、十五张 WebP 卡图和版本清单位于 skill-visuals/；52 张换图素材与来信、回礼保留。根目录预览保持不变。新入口的草稿独立存储。

更新该入口时，请同步整个构建目录，包含 assets/skill-cards/。version.json 用于核对当前预览的源码版本与资源数量。
