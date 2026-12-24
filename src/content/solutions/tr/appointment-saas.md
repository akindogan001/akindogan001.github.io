---
title: Randevu Yönetimi SaaS
summary: Farklı sektörlerdeki işletmelerin kullanabileceği bir randevu yönetim sistemi.
category: personal
layers: [integration, decision]
stack: [csharp, dotnet, efcore, react, typescript]
status: completed
order: 21
flow:
  - { type: ui, label: "Web arayüzü (React + TypeScript)", layer: decision }
  - { type: service, label: "Uygulama servisi (.NET)", layer: integration }
  - { type: store, label: "Veritabanı (Entity Framework)", layer: integration }
decisions:
  - decision: Her sektör için ayrı bir uygulama yerine, işletmenin ihtiyacına göre uyarlanan ortak bir altyapı.
    why: Randevunun temel akışı sektörler arasında benzerdir; ortak çekirdek bir kez geliştirilir ve bakımı tek yerden yapılır.
---

## Fikir

Randevuyla çalışan farklı sektörlerdeki işletmelerin aynı altyapıyı kendi ihtiyaçlarına göre kullanabileceği bir randevu yönetim sistemi.

## Yaklaşım

- React ve TypeScript ile web arayüzü, .NET ile uygulama tarafı.
- Entity Framework ile veri erişimi.
- Sektöre özel ayrı sürümler yerine tek kod tabanı.

## Durum

Kişisel proje. Tamamlandı, henüz yayında değil.
