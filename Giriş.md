```mermaid
---
title: Belge Yapısı
---

graph TD
  K@{ shape: doc, label: "Kanun" }
  ksm[kısım]
  blm[bölüm]
  bap[bap]
  ayr[ayırım]
  fsl[fasıl]
  
  K --> giriş --> kitap --> ksm
  ksm --> blm & bap
  blm --> ayr
  bap --> fsl
  subgraph alt
    b1 --> b2 --> b3 --> b4 --> b5 --> b6
  end
  ayr --> b1
  fsl --> b1
  b6 --> madde --> fıkra --> bent --> altbent
```
