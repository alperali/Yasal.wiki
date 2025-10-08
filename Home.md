```mermaid
---
title: Belge Yapısı
---

graph TD
  K@{ shape: doc, label: "Kanun" }
  gir1[giriş]
  gir2[giriş]
  ktp[kitap]
  ksm[kısım]
  blm[bölüm]
  bap[bap]
  ayr[ayırım]
  fsl[fasıl]
  
  K --> gir1 & ktp & gir2 & ksm & blm
  gir1 --> ktp
  gir2 --> ksm
  ktp --> ksm
  ksm --> blm & bap
  blm --> ayr
  bap --> fsl
  subgraph -
    b1 --> b2 --> b3 --> b4 --> b5 --> b6
  end
  ayr --> b1
  fsl --> b1
  b6 --> madde --> fıkra --> bent --> altbent
```
