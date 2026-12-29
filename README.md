# HatSezgi

**Telefonda dolandırıcılığa karşı ödeme anı uyarı sistemi**

HatSezgi, tanımadığı biriyle telefondayken para göndermeye çalışan kişiyi fark eder; onu ve bankasını para gitmeden uyarır. Uyarı kısmı konuşmayı dinlemez, yalnızca duruma bakar.

> **Durum:** Fikir ve tasarım aşaması tamamlandı, geliştirme başlangıç aşamasında. Bu depoda henüz çalışan sürüm yok; kod eklendikçe bu sayfa güncellenecek.

## Sorun

Dolandırıcılar kendini savcı, polis ya da bankacı diye tanıtıp insanlara telefonda para gönderttiriyor. Parayı hesap sahibi kendi gönderdiği için şifre ve kimlik doğrulama işe yaramıyor.

## Nasıl çalışacak?

1. Kullanıcı bir kez açık izin verir ve güvendiği bir yakınını seçer.
2. Banka uygulamasında "Gönder"e basınca banka, risk puanı ister.
3. Puan, operatör ve banka sinyallerinden hesaplanır.
4. Puan yüksekse tam ekran uyarı çıkar ve para kısa süre bekletilir. İşlem iptal edilmez.
5. Kullanıcı isterse yakınını arar ya da aramayı dolandırıcıyı oyalayan yapay zekâ "teyze"ye devreder.

## Mimari

```mermaid
flowchart LR
    K[Kullanıcı] -->|Gönder| B[Demo banka uygulaması]
    B -->|yeni alıcı, tutar| R[Risk puanı sunucusu]
    O[Operatör simülatörü] -->|aktif görüşme, ilk arama, süre, yönlendirme, yeni SIM| R
    R -->|0-100 puan ve nedenleri| B
    R --> P[Banka izleme paneli]
    B -->|puan yüksekse| U[Uyarı ve bekletme]
    U --> Y[Güvenilen yakını ara]
    U --> T[Teyze botu]
    T -->|IBAN, numara, taktik| I[İnsan kontrolü]
    I --> R
```

## Bileşenler

| Bileşen | Görevi | Planlanan teknoloji |
|---|---|---|
| Operatör simülatörü | Sentetik görüşme sinyalleri üretir | Python |
| Risk puanı sunucusu | Kurallarla 0-100 arası, nedenleri açık bir puan verir | Python, FastAPI, PostgreSQL |
| Demo banka uygulaması | Para gönderme ekranı ve uyarı | Web |
| Banka izleme paneli | Puanı ve nedenlerini gösterir | Web |
| Teyze botu | Dolandırıcıyı oyalar, verdiği bilgileri not eder | WebRTC, konuşma tanıma, dil modeli, seslendirme |

Gerçek operatör ve banka verisi kullanılmaz. Prototip tamamen simülasyonla çalışacaktır.

## API taslağı

Tasarım aşamasındadır, değişebilir.

`POST /risk-score`

```json
{
  "active_call": true,
  "first_time_caller": true,
  "call_duration_sec": 840,
  "call_forwarding": false,
  "recent_sim_change": false,
  "new_recipient": true,
  "amount_try": 25000
}
```

Örnek yanıt (değerler temsilidir):

```json
{
  "score": 85,
  "action": "warn_and_hold",
  "reasons": ["aktif görüşme", "ilk kez arayan numara", "yeni alıcı"]
}
```

## Gizlilik

- Açık rıza olmadan çalışmaz, izin istendiğinde geri alınabilir.
- Bankaya arayan numara ya da konuşma değil, yalnızca puan ve nedenleri gider.
- Teyze ancak arama ona devredilince dinler.
- Teyzenin bulduğu hiçbir IBAN, insan onayı olmadan listeye girmez.

## Yol haritası

- [ ] Operatör simülatörü ve risk puanı sunucusu
- [ ] Demo banka uygulaması ve uyarı ekranı
- [ ] Banka izleme paneli
- [ ] Basit teyze konuşması
- [ ] En az 200 sentetik senaryoyla test
- [ ] Doğal konuşan teyze ve IBAN çıkarma
- [ ] En az 20 gönüllüyle kullanıcı testi

## Ekip

[@YusufAliAkyol0309](https://github.com/YusufAliAkyol0309) · [@sukrumert37](https://github.com/sukrumert37) · [@zegemenim](https://github.com/zegemenim)
