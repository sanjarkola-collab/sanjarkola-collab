# Merhaba, ben `sanjarkola-collab`

Windows 10/11 sistem otomasyonu, düşük gecikmeli modüler PowerShell CLI araçları ve 3B **PropTech / CBS (GIS)** web platformları geliştiriyorum.

---

## Öne Çıkan Açık Kaynak Projeler

| Proje | Açıklama | Teknolojiler |
| --- | --- | --- |
| [**KaanUtil**](https://github.com/sanjarkola-collab/KaanUtil) | Windows 10/11 için tek-sahip sözleşmeli, geri alınabilir sistem optimizasyonu, 2026 AI/gizlilik/reklam temizliği, SecureCore güvenlik sertleştirme, şifreli DNS/NextDNS, modüler sürücü yönetimi, artık kalıntı denetimi ve `< 2 MB` taşınabilir paketli WPF masaüstü aracı. | `PowerShell 5.1/7+` `WPF` `WinGet` `Cloudflare Workers` |
| [**Arsenik CLI**](https://github.com/sanjarkola-collab/arsenik-cli) | Windows PowerShell 5.1 & 7+ için `< 100 ms` soğuk başlatmalı modüler terminal profili, saf .NET hızlı ağ/DoH telemetrisi, 5+1 motorlu çapraz hız/Bufferbloat analizörü (`hiz-capraz` v3) ve 4 katmanlı sistem güncelleyici. `KaanUtil` gömülü konsol profilinin üst kaynağıdır. | `PowerShell 5.1/7+` `CLI` `TrueColor HUD` `.NET` |
| [**Saray Emlak Parsel Platformu**](https://github.com/sanjarkola-collab/saray-emlak-parsel) | Amasya ve Türkiye geneli (81 İl / 973 İlçe) için 3B Parsel & Güneş/Gölge Haritası, 3194 İmar / 5403 Tarım / GES / Kat Karşılığı analizleri, IQR emsal fiyat değerleme, sanal drone videosu, SQLite portföy CRM ve PWA çevrimdışı kabuk sunan sıfır bağımlılıklı PropTech platformu. | `Node.js 22+` `MapLibre GL v4` `node:sqlite` `PWA` |

---

## Ekosistem & Mühendislik İlkeleri

- **Çift Motor Uyumluluğu & Kültür Güvenliği:** Tüm PowerShell araçları hem Windows PowerShell 5.1 hem PowerShell 7+ üzerinde, Türkçe (`tr-TR`) kültür güvenliği (`OrdinalIgnoreCase` / `CultureInvariant`) ve UTF-8 BOM + CRLF standartlarıyla CI tarafından doğrulanır.
- **Fail-Closed & Geri Alınabilirlik:** SHA-256 doğrulamalı sürüm dağıtımı, sıfır düz metin sır (Windows DPAPI yerel kasa), `-DryRun` ön izleme ve atomik durum yedekli geri alma (`Undo`).
- **KaanUtil ↔ Arsenik CLI Paritesi:** `arsenik-cli` alt sistemleri AST tabanlı `Sync-KaanProfile.ps1` hattıyla `KaanUtil` içine tek kaynak doğrulamasıyla senkronize edilir.

---

## Teknoloji Yığını

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MapLibre GL](https://img.shields.io/badge/MapLibre_GL-396CB2?style=flat-square&logo=mapbox&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
