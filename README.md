<p align="center">
  <img src="https://app.aqenta.com.tr/logo.png" alt="Aqenta" width="200"/>
</p>

<h1 align="center">Aqenta Connect İndir</h1>

<p align="center">
  <strong>Restoran yazıcı, ÖKC ve yerel donanım köprüsü</strong><br/>
  Windows masaüstü uygulaması — yazıcı, mali cihaz ve para çekmecesi yönetimi
</p>

<p align="center">
  <a href="https://github.com/akin-umit/aqenta-connect-releases/releases/tag/v1.4.0">
    <img src="https://img.shields.io/badge/current-v1.4.0-00b894?style=for-the-badge" alt="Current v1.4.0"/>
  </a>
  <a href="https://github.com/akin-umit/aqenta-connect-releases/releases/download/v1.4.0/AqentaConnect.zip">
    <img src="https://img.shields.io/badge/download-AqentaConnect.zip-0984e3?style=for-the-badge&logo=windows" alt="Download AqentaConnect.zip"/>
  </a>
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge" alt=".NET"/>
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-blue?style=for-the-badge" alt="Windows 10/11 x64"/>
</p>

---

## Current Release

| Alan | Değer |
|------|-------|
| Current stable/active | `v1.4.0` |
| mandatory | `false` |
| Rollback | `v1.3.22` |
| Release URL | https://github.com/akin-umit/aqenta-connect-releases/releases/tag/v1.4.0 |
| Download URL | https://github.com/akin-umit/aqenta-connect-releases/releases/download/v1.4.0/AqentaConnect.zip |
| EXE SHA256 | `8e18627c03ddc7a334e3072065b3446a27f9ee284cb31c3010bc42af289a9f4d` |
| ZIP size | `58622296` |
| ZIP content | `AqentaConnect.exe` |

Checksum ZIP dosyası için değil, ZIP içindeki `AqentaConnect.exe` dosyasının SHA256 değeridir.

## İndirme

Current dağıtım paketi:

[AqentaConnect.zip indir](https://github.com/akin-umit/aqenta-connect-releases/releases/download/v1.4.0/AqentaConnect.zip)

Paket içeriği:

```text
AqentaConnect.zip
└── AqentaConnect.exe
```

Bu repo public/download odaklı release reposudur. Ana SaaS proje dokümantasyonu ve kaynak kodu ayrı repodadır.

## Kurulum

1. `AqentaConnect.zip` dosyasını indirin.
2. ZIP içinden `AqentaConnect.exe` dosyasını çıkarın.
3. `AqentaConnect.exe` dosyasını çalıştırın.
4. Restoran panelinde **Ayarlar → Donanım & Yazıcı** ekranına gidin.
5. **Program Lisans Gönder** butonunu kullanın.
6. Program lisansı ve config bilgisi otomatik alır.

Current akışta kullanıcıya manuel token veya kurulum kodu gösterilmez. Token/kod kopyalama current kurulum yolu değildir.

Config `installation_id + installation_secret` kimliğiyle oluşur. Secret değeri kullanıcıya, README'ye, loga veya rapora yazılmamalıdır.

## Teknik Mimari Özeti

v1.4.0, agent runtime'ını direct Supabase REST bağımlılığından Edge Gateway modeline taşıyan controlled release'tir.

| Alan | v1.4.0 davranışı |
|------|------------------|
| Agent kimliği | `installation_id + installation_secret` |
| Heartbeat | `agent-connect-heartbeat` |
| Print jobs | `agent-connect-print-jobs` |
| `agent_instances` | Direct REST write yerine gateway |
| `print_jobs` | Direct REST poll/update yerine gateway |

Çözülen ana problemler:

- `agent_instances` direct REST 401 sorunu çözüldü.
- `/rest/v1/print_jobs` direct REST 401 sorunu çözüldü.
- Agent direct `/rest/v1/print_jobs` poll/update yapmaz.
- Tenant context client payload'ından değil, installation kaydından türetilir.
- Service-role write yalnızca Edge Function içinde yapılır.

Print job gateway action modeli:

- `poll`
- `mark_printing`
- `mark_printed`
- `mark_failed`

## Status Transition Guard

`agent-connect-print-jobs` v1.4.0 ile server-side transition guard kullanır.

| Geçiş | Davranış |
|-------|----------|
| `queued/pending -> printing` | izinli |
| `printing -> done` | izinli |
| `queued/pending/printing -> error` | izinli |
| `done -> printing/error` | kapalı |
| `error -> printing/done` | kapalı |
| repeated action | idempotent / no-op |

`self_update` failure path artık job'u `printing` durumunda bırakmayacak şekilde düzeltilmiştir.

## Auto-Update

Agent update kontrolünü `agent_versions` active satırı üzerinden yapar.

v1.4.0 dağıtım modeli:

1. Active sürüm `1.4.0`, `mandatory=false`.
2. Agent GitHub Release ZIP dosyasını indirir.
3. ZIP içinden `AqentaConnect.exe` alınır.
4. EXE SHA256 doğrulanır.
5. Doğrulama başarılıysa EXE değiştirilir ve program yeniden başlatılır.
6. Başarısız olursa rollback mekanizması devreye girer.

v1.3.22 → v1.4.0 auto-update testi GO vermiştir.

## Test Kanıtları

- v1.4.0 manual canary GO.
- Controlled `print_jobs` transition test GO.
- v1.3.22 → v1.4.0 auto-update GO.
- `/api/health` version=1.4.0 doğrulandı.
- Heartbeat gateway başarılı.
- `agent_instances.agent_version=1.4.0` doğrulandı.
- `/rest/v1/print_jobs` 401 tekrar etmedi.
- Queue boş kaldı.
- `mandatory=true` yapılmadı.

## Sürüm Geçmişi

### v1.4.0 — current stable/active

- Gateway identity: `installation_id + installation_secret`.
- Heartbeat gateway: `agent-connect-heartbeat`.
- Print jobs gateway: `agent-connect-print-jobs`.
- Direct REST 401 sorunları çözüldü.
- Status transition guard eklendi.
- `self_update` failure path düzeltildi.
- Controlled canary ve auto-update testleri GO verdi.

### v1.3.22 — rollback/history

- v1.4.0 için ana rollback sürümüdür.
- Program Lisans Gönder / bootstrap düzeltmeleri içerir.
- v1.4.0 sorununda active sürüm v1.3.22'ye alınabilir.

### v1.3.21 / v1.3.20 / v1.3.18 — history/rollback

- v1.3.21: lisans bekleme / Program Lisans Gönder UX düzeltmeleri.
- v1.3.20: disk IO, polling, heartbeat, updater checksum hardening.
- v1.3.18: önceki rollback zincirinde korunur.

Eski v1.3.x sürümler current download veya current stable olarak gösterilmez.

## Rollout Notları

- Broad müşteri rollout kontrollü yapılmalıdır.
- Aktif gerçek müşteri agent yoksa v1.4.0 controlled active kabul edilir.
- `mandatory=false` korunmalıdır.
- Force/self_update print job ilk rollout aracı olarak kullanılmamalıdır.
- Rollback gerektiğinde v1.4.0 pasifleştirilip v1.3.22 tekrar active yapılabilir.

## Sonraki Faz

`Aqenta Connect v1.5 / v1.4.x — Pending Device, Agent Control ve Kill Switch`

Backlog:

- Pending-device registration.
- Panel cihaz yönetimi.
- Installation pause/revoke.
- Desired version / targeted update.
- Restaurant/branch/installation scoped kill switch.
- Gateway policy hardening.
- Installer/setup profesyonel akış.

## Destek

- Web: https://aqenta.com.tr/destek
- E-posta: destek@aqenta.com.tr

---

<p align="center">
  <sub>Copyright © 2024–2026 Aqenta Teknoloji A.Ş. Tüm hakları saklıdır.</sub>
</p>
