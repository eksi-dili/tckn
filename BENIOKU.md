# tckn

T.C. kimlik numarasını biçim olarak doğrulayan Eksi kütüphanesi. Numaranın 11 haneli olduğuna, ilk hanenin 0
olmadığına ve 10. ile 11. denetim hanelerinin tuttuğuna bakar. Numaranın gerçekten birine ait olup olmadığını
**göstermez**; yalnızca yazım hatalarını yakalar.

## Kurulum
```
eksi al github.com/eksi-dili/tckn
```

## Kullanım
```eksi
"github.com/eksi-dili/tckn" kullan

tckn.geçerli_mi("10000000146") yazdır       # doğru
tckn.sorunu("12345678901") yazdır           # 10. hane tutmuyor
tckn.sorunu("10000000146") yazdır           # (boş metin: geçerli)
```

| İşlev | Ne yapar |
|---|---|
| `tckn.geçerli_mi(no)` | geçerliyse `doğru` |
| `tckn.sorunu(no)` | geçerliyse `""`, değilse nedeni: "11 hane olmalı, 3 hane var", "yalnızca rakam olmalı", "ilk hane 0 olamaz", "10. hane tutmuyor", "11. hane tutmuyor" |

Baştaki ve sondaki boşluklar yok sayılır.

## Testler
```
eksi test tckn.eksi
```

## Lisans
MIT
