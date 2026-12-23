[English](README.md) | [简体中文](README.zh-CN.md)

BlackSDR B210mini 克隆版 FPGA 镜像（Artix-7），UHD 4.x 时代。
来源：供应商捆绑包（B210mini），与 lte-system 的
firmware/uhd/blacksdr-B210mini-clone/usrp_b210_fpga.bin 为同一文件。

SHA256: 8E2ACCE1F987D8452D845705C9C27879171724A99B87C640D0E1473E256FE69A
Size: 3825788 字节（usrp_b210_fpga.blacksdr.bin）

用途：Dockerfile.uhd4 将其安装为
/usr/share/uhd/images/usrp_b210_fpga.bin（UHD 4.1 与该板卡配对）。
空口实测：在序列号 2548123 上加载 100%（fx3 clean）；仅被
UHD-3.9 兼容版本号检查拒绝（期望 10，镜像报告 16）。

## B2xx FX3 固件（UHD 4.x 套件）

- `usrp_b200_fw.hex`（514346 B）+ `usrp_b200_bl.img`（20272 B）
- 来源：从 vm-sdr 上可用的 4.x 镜像套件中提取
  （已验证：使用这些确切文件时寄存器回环通过）。
- UHD 4.1 要求存在 fw.hex；缺少时会以
  "Could not find the image 'usrp_b200_fw.hex'" 检测失败。
