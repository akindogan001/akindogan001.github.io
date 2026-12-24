---
title: Saha Log Analizi ve Trafik Tekrarı
summary: Robotlu bir depo sahasının günlük loglarını içe aktarıp trafik akışını ve proses detaylarını harita üzerinde yeniden oynatan analiz aracı.
category: monitoring
layers: [field, integration, decision]
stack: [csharp, dotnet, webview2, react, typescript]
order: 5.5
flow:
  - { type: device, label: "Robotlar, terminaller ve saha servisleri (günlük loglar)", layer: field }
  - { type: service, label: "İçe aktarma ve format tanıma", layer: integration }
  - { type: store, label: "Yerel önbellek + birleşik zaman dizini", layer: integration }
  - { type: ui, label: "Harita üzerinde tekrar oynatma ve olay akışı", layer: decision }
decisions:
  - decision: Log formatı dosya adından değil, içeriğindeki kolon başlıklarından tanınır.
    why: Farklı bileşenler aynı dosya adıyla farklı formatlarda log üretebilir; içerik daha güvenilir bir kaynaktır.
  - decision: Robot konumları içe aktarma sırasında önbelleğe ayrı sütunlar olarak yazılır.
    why: Oynatma sırasında ham dosyaya dönmek gerekmez; zaman çizelgesinde gezinmek akıcı kalır.
    cost: Önbellek daha fazla yer kaplar.
  - decision: Tüm kaynaklar içe aktarmada tek bir zaman dizininde birleştirilir.
    why: Birçok dosyayı her açılışta yeniden sıralamak gerekmez; farklı kaynaklardaki olaylar aynı zaman çizgisinde okunur.
---

## Problem

Sahada bir gecikme ya da duruş olduğunda nedeni, farklı formatlardaki çok sayıda log dosyasına dağılmış oluyordu. O anda sahada ne yaşandığını dosyaları tek tek okuyarak anlamak zordu.

## Yaklaşım

- Bir günün log klasörü topluca içe aktarılır, her dosyanın formatı otomatik tanınır.
- Aynı cihazın farklı loglardaki kimlikleri tek bir cihaz kaydında birleştirilir.
- Robotların hareketi harita üzerinde zaman çizelgesiyle yeniden oynatılır; olaylar aynı anda akış olarak gösterilir.
- Önemli anlar işaretlenip sonradan tekrar incelenebilir.
