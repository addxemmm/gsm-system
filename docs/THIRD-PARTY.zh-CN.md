[English](THIRD-PARTY.md) | [简体中文](THIRD-PARTY.zh-CN.md)

# 第三方分发说明

项目 MIT 许可仅适用于项目自有代码。原生 OpenBTS、smqueue、subscriberRegistry、
liba53、libcoredumper、UHD、cppzmq、Asterisk、Ubuntu 软件包及固件保留各自条款。
本文不构成权利认证。

## 精确源码与声明文件

- 发布源码归档包含固定版本的 `third_party` 树（含已初始化递归子模块与 coredumper 归档）、
  本地补丁、构建脚本及干净种子。`VENDOR-REVISIONS.tsv` 记录版本/来源；
  `SOURCE-REVISION` 关联项目提交。发布附件包含其 SHA-256。
- 最终镜像包含发现的原生上游 LICENSE/COPYING/NOTICE/COPYRIGHT 文件，位于
  `/usr/share/doc/gsm-system/upstream-notices`，并附带本文及项目许可。发行版软件包的
  版权文件保留在 `/usr/share/doc`。源码归档保留完整源码树及其原始声明文件，而不仅是这些
  选定的 notice 文件名。
- 每次镜像发布都必须附带对应源码归档，并使其与二进制一同持续可用。不要将整张镜像标注为
  “MIT”。分发前应核验各组件的精确条款、修改以及任何源码提供义务；收集 notice 不等于
  法律合规认证。

## 随附板卡固件

`firmware/uhd/README.md` 说明了 BlackSDR FPGA 的供应商捆绑来源以及可用的 UHD 4.x FX3
固件集。本仓库未提供供应商再分发条款。按用户要求进行的镜像发布保留这些既有硬件输入；
该请求以及本来源说明都不构成供应商许可授权。维护者仍需对适用固件条款负责。

## 数据卫生

发布门禁检查签约/SIP/RRLP 空表、白名单化的 TMSI schema 版本元数据、固件校验和以及活动的
类凭据样式 Asterisk 指令，且不记录其值。Docker 与源码打包从 schema 加允许的 VERSION=7
记录重建种子数据库；历史数据库页绝不会复制进最终层。旧归档与现网卷被排除在外。
