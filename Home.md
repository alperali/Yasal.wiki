```mermaid
---
title: Belge Yapısı
---

graph TD
  K@{ shape: doc, label: "Kanun" }
  ksm[kısım]
  blm[bölüm]
  bap[bap]
  ayr[ayırım *]
  fsl[fasıl]
  
  K --> giriş --> kitap --> ksm
  ksm --> blm & bap
  blm --> ayr
  bap --> fsl
  subgraph **
    b1 --> b2 --> b3 --> b4 --> b5 --> b6
  end
  ayr --> b1
  fsl --> b1
  b6 --> madde --> fıkra --> bent --> altbent
```

\* : Büyük Türkçe Sözlük'te `ayırım` diye bir sözcük yoktur. Ancak 6098, 6100, 6102 gibi kanunlarda "fasıl" yerine kullanıldığı görülmüştür. Bu nedenle belge yapısındadır.

\** : Bunlar alt başlıklardır. Bölüm ile Madde arasında bazı metinlerde görülmüştür. Büyük metinlerde 6-7 aşamaya kadar uzanmaktadır.
