# eta-112-win

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Windows-informational)
![Python](https://img.shields.io/badge/python-3-blue)

Pardus ETAP akıllı tahtaların BIOS parolasını, MAC adresini ve Windows ürün anahtarını, tahtada çalışan Windows'tan okuyan ve değiştiren araç. Linux için yazılmış [eta-112](https://github.com/enseitankado/eta-112) bakım aracının Windows portudur ve yalnız [desteklenen modellerde](#desteklenen-tahtalar) çalışır.

> Yazma işlemleri BIOS'un bulunduğu SPI flash çipini doğrudan değiştirir; yanlış bir yazma tahtayı açılmaz hâle getirebilir. Yazmadan önce yedek alın: [kılavuzdaki ayrıntılar](MANUAL.md#canlı-yazma-ve-donanım-notları).

## Hızlı başlangıç

**Yönetici** olarak bir PowerShell açıp yapıştırın. Betik Python'u kurar, depoyu indirir ve menüyü açar:

```powershell
irm https://raw.githubusercontent.com/enseitankado/eta-112-win/main/baslat.ps1 | iex
```

Elle çalıştırma:

```bat
python eta-112-win.py             :: menü
python eta-112-win.py bios read   :: BIOS parolasını oku
python eta-112-win.py wkey read   :: Windows anahtarını oku
```

Menüde ok tuşları ve Enter ile seçin; **Esc** bir geri gider, ana menüde iki kez **Esc** çıkar. Bütün komutlar [kılavuzun komut başvurusunda](MANUAL.md#komut-başvurusu).

## Neyin ne gerektirdiği

Windows anahtarını ve MAC adresini okumak ek bir şey istemez. BIOS parolasına ve flash'a yazmaya ulaşmak için CHIPSEC ve bir çekirdek sürücüsü gerekir:

```mermaid
flowchart LR
    A["eta-112-win"] --> B["Windows API<br/>(sürücüsüz)"]
    A --> C["CHIPSEC +<br/>çekirdek sürücüsü"]
    B --> D["Windows anahtarı oku<br/>MAC oku, model saptama"]
    C --> E["BIOS parolası oku"]
    C --> F["BIOS parolası yaz / sil<br/>Windows anahtarı değiştir"]
    F --> G["Geri okuyarak doğrulama"]
```

Sürücü tek komutla kurulur. Yüklenebilmesi için Secure Boot ve HVCI kapalı, test imzalama açık olmalıdır:

```powershell
powershell -ExecutionPolicy Bypass -File tools\surucu-kur.ps1
```

MAC adresini değiştirmek Windows'ta otomatik değildir; Realtek'in kendi aracı gerekir. Ayrıntı [kılavuzda](MANUAL.md#chipsec-ve-sürücü-spi-erişimi).

## Desteklenen tahtalar

| Model | Anakart | BIOS | Windows'ta durum |
|---|---|---|---|
| Faz 1 Vestel Intel | VESTEL 14MB24A | AMI Aptio 4.6.5 | Donanımda denenmedi; araç uyarı verir |
| Faz 2 Vestel AMD | VESTEL 14MB37C1 | AMI Aptio L0.30 | Okuma doğrulandı, yazma yok |
| Faz 2 Vestel Intel | VESTEL 14MB57 | AMI Aptio 4.6.5 | Okuma ve yazma doğrulandı |

Faz 1 Intel, doğrulanmış 14MB57 ile aynı Intel yöntemini kullanır. AMD tahtada yazmak için `--dump`/`--out` çevrimdışı modu ya da Linux'taki eta-112 kullanılır.

## Belgeler

| Belge | İçerik |
|---|---|
| [Kılavuz (MANUAL.md)](MANUAL.md) | Kurulum, CHIPSEC ve sürücü, komutlar, çevrimdışı mod, işlem süreleri, güvenlik, sorun giderme |
| [eta-112](https://github.com/enseitankado/eta-112) | Linux'taki üst proje |

## Bir ricam

Araç işinizi gördüyse GitHub'da yıldız bırakın. Yıldız, aynı sorunu yaşayan başka birinin depoyu bulmasını kolaylaştırıyor; onca saatin birinin işine yaradığını görmek de güzel oluyor.

## Lisans

GPL-3.0-or-later. Geliştirici Özgür Koca ([ozgurkoca.com](https://ozgurkoca.com)).
