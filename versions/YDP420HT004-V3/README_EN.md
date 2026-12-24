<p align="left"><img alt="OSPTEK" src="../../images/logo.png" width="200" /></p>

<h1 align="center">OSPTEK 4.2″ RLCD Display 300×400 (YDP420HT004-V3)</h1>

<p align="center"><b>RLCD module · SPI · ST7305</b></p>

<p align="center"><a href="./README.md">简体中文</a> | English · <a href="../../README_EN.md">Family index</a></p>

<p align="center">
  <img alt="Interface: SPI" src="https://img.shields.io/badge/Interface-SPI-27AE60?style=flat-square" />
  <img alt="Driver: ST7305" src="https://img.shields.io/badge/Driver-ST7305-E7352C?style=flat-square" />
  <img alt="Touch: FT3269" src="https://img.shields.io/badge/Touch-FT3269-F39C12?style=flat-square" />
</p>

<p align="center"><img alt="OSPTEK 4.2&quot; 300×400 RLCD module product image" src="./images/product.png" width="640" /></p>

## Contents

- [Specifications](#specifications)
- [Resources](#resources)
- [Repository layout](#repository-layout)
- [Buy](#buy)
- [Support](#support)

---

## Specifications

| Item | Spec |
| ---- | ---- |
| Size | 4.2 inch |
| Type | RLCD |
| Resolution | 300×400 |
| Outline | 73.60 x 100.20 x 1.79 mm |
| Active area | 63.6 x 84.8 mm |
| Interface | SPI |
| Driver IC | ST7305 |
| Touch IC | FT3269 |

> Full outline, FPC definition, power, and timing follow the product datasheet / driver IC datasheet.

## Resources

| Category | File |
| ---- | ---- |
| Datasheet | [`HSD 4.2” 300x400 Mono_转图说明.pdf`](./datasheets/HSD%204.2%E2%80%9D%20300x400%20Mono_%E8%BD%AC%E5%9B%BE%E8%AF%B4%E6%98%8E.pdf) |
| Datasheet | [`ST7305_V1.2.pdf`](./datasheets/ST7305_V1.2.pdf) |
| Datasheet | [`DATA_SHEET_FT3269_Preliminary_V0.1_20210609.pdf`](./datasheets/DATA_SHEET_FT3269_Preliminary_V0.1_20210609.pdf) |
| Datasheet | [`YDP420HT004-V3.pdf`](./datasheets/YDP420HT004-V3.pdf) |
| CAD file | [`YDP420HT004-V3.dwg`](./cad/YDP420HT004-V3.dwg) |
| CAD file | [`YDP420HT004-V3_外形图.pdf`](./cad/YDP420HT004-V3_%E5%A4%96%E5%BD%A2%E5%9B%BE.pdf) |
| Adapter materials | [`SCH_2.9&4.2TP二合一转接板.pdf`](./adapter/SCH_2.9%264.2TP%E4%BA%8C%E5%90%88%E4%B8%80%E8%BD%AC%E6%8E%A5%E6%9D%BF.pdf) |
| Adapter materials | [`YDP420HT004-V3转接板V1.0.pdf`](./adapter/YDP420HT004-V3%E8%BD%AC%E6%8E%A5%E6%9D%BFV1.0.pdf) |

## Repository layout

```text
display-rlcd-4.2inch-300x400/ # repo root (nav: ../../README_EN.md; sample projects under root examples/)
└── versions/
    └── YDP420HT004-V3/        # full materials for this part number
        ├── README.md
        ├── README_EN.md
        ├── osptek.yml
        ├── images/
        ├── datasheets/       # product datasheet + driver/touch IC datasheets
        ├── cad/              # outline/cover CAD
        └── adapter/          # adapter board materials + photos
```

## Buy

See the [repo home page](../../README_EN.md#where-to-buy).

## Support

See the [repo home page](../../README_EN.md#support).

---

<p align="center"><sub>© 2026 OSPTEK · Materials in this repository are licensed under CC BY 4.0</sub></p>
