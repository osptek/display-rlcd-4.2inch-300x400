<p align="left"><img alt="OSPTEK" src="../../images/logo.png" width="200" /></p>

<h1 align="center">OSPTEK 4.2″ RLCD 显示屏 300×400（YDP420HT004-V3）</h1>

<p align="center"><b>RLCD 模组 · SPI · ST7305</b></p>

<p align="center"><a href="./README_EN.md">English</a> | 简体中文 · <a href="../../README.md">规格族索引</a></p>

<p align="center">
  <img alt="Interface: SPI" src="https://img.shields.io/badge/Interface-SPI-27AE60?style=flat-square" />
  <img alt="Driver: ST7305" src="https://img.shields.io/badge/Driver-ST7305-E7352C?style=flat-square" />
  <img alt="Touch: FT3269" src="https://img.shields.io/badge/Touch-FT3269-F39C12?style=flat-square" />
</p>

<p align="center"><img alt="OSPTEK 4.2 寸 300×400 RLCD 模组宣传图" src="./images/product.png" width="640" /></p>

## 目录

- [规格参数](#规格参数)
- [相关资料](#相关资料)
- [仓库结构](#仓库结构)
- [购买链接](#购买链接)
- [技术支持](#技术支持)

---

## 规格参数

| 项目 | 规格 |
| ---- | ---- |
| 尺寸 | 4.2 英寸 |
| 类型 | RLCD |
| 分辨率 | 300×400 |
| 外形尺寸 | 73.60 x 100.20 x 1.79 mm |
| 有效显示区域 | 63.6 x 84.8 mm |
| 接口 | SPI |
| 驱动 IC | ST7305 |
| 触摸驱动 | FT3269 |

> 完整外形尺寸、FPC 定义、供电与时序以产品规格书 / 驱动手册为准。

## 相关资料

| 分类 | 文件 |
| ---- | ---- |
| 规格文档 | [`HSD 4.2” 300x400 Mono_转图说明.pdf`](./datasheets/HSD%204.2%E2%80%9D%20300x400%20Mono_%E8%BD%AC%E5%9B%BE%E8%AF%B4%E6%98%8E.pdf) |
| 规格文档 | [`ST7305_V1.2.pdf`](./datasheets/ST7305_V1.2.pdf) |
| 规格文档 | [`DATA_SHEET_FT3269_Preliminary_V0.1_20210609.pdf`](./datasheets/DATA_SHEET_FT3269_Preliminary_V0.1_20210609.pdf) |
| 规格文档 | [`YDP420HT004-V3.pdf`](./datasheets/YDP420HT004-V3.pdf) |
| CAD 图纸 | [`YDP420HT004-V3.dwg`](./cad/YDP420HT004-V3.dwg) |
| CAD 图纸 | [`YDP420HT004-V3_外形图.pdf`](./cad/YDP420HT004-V3_%E5%A4%96%E5%BD%A2%E5%9B%BE.pdf) |
| 转接板资料 | [`SCH_2.9&4.2TP二合一转接板.pdf`](./adapter/SCH_2.9%264.2TP%E4%BA%8C%E5%90%88%E4%B8%80%E8%BD%AC%E6%8E%A5%E6%9D%BF.pdf) |
| 转接板资料 | [`YDP420HT004-V3转接板V1.0.pdf`](./adapter/YDP420HT004-V3%E8%BD%AC%E6%8E%A5%E6%9D%BFV1.0.pdf) |

## 仓库结构

```text
display-rlcd-4.2inch-300x400/ # 仓库根（导航见 ../../README.md，示例工程见根目录 examples/）
└── versions/
    └── YDP420HT004-V3/        # 本料号完整资料
        ├── README.md
        ├── README_EN.md
        ├── osptek.yml
        ├── images/
        ├── datasheets/       # 产品规格书 + 驱动/触摸 IC 数据手册
        ├── cad/              # 外形/盖板 CAD
        └── adapter/          # 转接板资料 + 转接板图片
```

## 购买链接

见[仓库首页](../../README.md#购买链接)。

## 技术支持

见[仓库首页](../../README.md#技术支持)。

---

<p align="center"><sub>© 2026 OSPTEK 鱼鹰光电 · 本仓库资料采用 CC BY 4.0 许可</sub></p>
