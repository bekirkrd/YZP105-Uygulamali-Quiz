# Görev 1 - Veri Analizi ve Olasılık

## Kullanılan Veri Seti: 6-7

- Toplam e-posta: 300
- Gerçek spam: 60
- Spam olarak işaretlenen: 80
- Tespit edilemeyen gerçek spam: 12

## 1. Sınıflandırma Hesaplamaları

- Doğru tespit edilen spam (TP): 60 - 12 = 48
- Yanlış işaretlenen normal e-posta (FP): 80 - 48 = 32
- Tespit edilemeyen spam (FN): 12
- Doğru sınıflandırılan normal e-posta (TN): 300 - 60 - 32 = 208

## 2. Sınıflandırma Tablosu

| Gerçek durum | Spam kararı | Normal kararı | Toplam |
|---|---:|---:|---:|
| Spam | 48 | 12 | 60 |
| Normal | 32 | 208 | 240 |
| Toplam | 80 | 220 | 300 |

## 3. Olasılık Hesaplamaları

### Gerçekten spam olma olasılığı

60 / 300 = 0,20 = %20

### Gerçek spamın tespit edilme olasılığı

48 / 60 = 0,80 = %80

### Spam olarak işaretlenen e-postanın gerçekten spam olma olasılığı

48 / 80 = 0,60 = %60

### Normal e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

32 / 240 = 0,1333 = yaklaşık %13,33

## Sonuç

Sistem gerçek spam mesajlarının %80'ini tespit etmektedir. Ancak spam olarak işaretlenen mesajların %40'ı aslında normal e-postadır. Bu nedenle sistemin karar mekanizmasının geliştirilmesi gerekmektedir.

Kontrol: 48 + 32 + 12 + 208 = 300
