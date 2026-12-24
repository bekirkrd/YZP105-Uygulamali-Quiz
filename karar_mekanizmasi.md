# Görev 3 - Karar Mekanizması Tasarlama

## Sistem 1: Daha fazla spam mesajı engelleme

Karar aralıkları:

- %60 ve üzeri: Spam
- %30 dahil, %60 altı: İnsan kontrolü
- %30 altı: Normal e-posta

## Sistem 2: Normal mesajların yanlış engellenmesini azaltma

Karar aralıkları:

- %90 ve üzeri: Spam
- %40 dahil, %90 altı: İnsan kontrolü
- %40 altı: Normal e-posta

## Karşılaştırmalı Karar Tablosu

| E-posta | Spam skoru | Sistem 1 | Sistem 2 |
|---|---:|---|---|
| A | %98 | Spam | Spam |
| B | %85 | Spam | İnsan kontrolü |
| C | %67 | Spam | İnsan kontrolü |
| D | %52 | İnsan kontrolü | İnsan kontrolü |
| E | %29 | Normal | Normal |
| F | %8 | Normal | Normal |

## Sistemlerin Karşılaştırılması

Sistem 1:
- 3 spam kararı
- 1 insan kontrolü
- 2 normal e-posta kararı

Sistem 2:
- 1 spam kararı
- 3 insan kontrolü
- 2 normal e-posta kararı

## Tercih ve Gerekçe

Üniversite ortamında Sistem 2'yi tercih ederim.

Öğrencilerin önemli ders duyurularını, sınav bilgilerini ve ödev bildirimlerini kaçırmaması önemlidir.

Sistem 2, şüpheli e-postaları doğrudan engellemek yerine insan kontrolüne yönlendirir. Böylece normal mesajların yanlış engellenme riski azaltılabilir.

Dezavantajı, insan kontrolü için daha fazla zaman ve iş gücü gerektirmesidir.

Gerçek e-posta etiketleri verilmediği için hangi sistemin daha doğru çalıştığı kesin olarak hesaplanamaz.
