# M2Dev yerel sunucu

4 Aralık 2026 incelemesi. Hedef, Windows bilgisayarda ayrı bir M2Dev örneği açıp masaüstü istemciden giriş, karakter seçimi ve haritaya girişi doğrulamak. Canlı FreeBSD örneği bu kurulumun dışında.

| Bileşen | İnceleme sonucu |
| --- | --- |
| [Sunucu kaynak kodu](m2dev-server-src/README.md) | `2151989`. CMake, C++20 ve C17. Windows ve FreeBSD kurulumları belgelenmiş. VS 2026 Build Tools, v145 ve SDK 10.0.26100.0 ile Windows x64 Release derlemesi tamamlandı. `db.exe`, `game.exe` ve `qc.exe` geçici dizinde üretildi. |
| [Sunucu dosyaları](m2dev-server/README.md) | `51da064`. Haritalar, quest kaynakları, proto dosyaları, SQL dökümleri ve Python işletim betikleri mevcut. `share/bin` başlangıçta boş. |
| MariaDB Server | Çalışır yerel servis veya erişilebilir komut satırı aracı bulunmadı. Kaynaktaki MariaDB Connector/C, veritabanı istemci kütüphanesi. Sunucunun kendi MariaDB örneğine ihtiyacı var. |
| Windows istemcisi | Masaüstündeki `m2dev-client` klasöründe EXE ve varlık kaynakları mevcut. İstemci kaynak deposu `a755511`. Kaynak `serverinfo.py`, `127.0.0.1:11000` (auth) ve `127.0.0.1:11011` (CH1) kullanıyor. Güncel EXE ve root paketiyle oyun içi uyumluluk açık. |

## Yerel kurulum sırası

1. Windows x64 Release olarak `db`, `game` ve `qc` hedeflerini derle. CMake 4.5.1 ile PowerShell'de `'-DCMAKE_POLICY_VERSION_MINIMUM=3.5'` argümanını tırnakla geçir ve VS Build Tools örneğini seç.
2. Ayrı bir yerel MariaDB örneği ve uygulama kullanıcısı hazırla. `sql/database_create` ile `account`, `common`, `log`, `player`, `hotbackup` şemalarını oluşturup ilgili dökümleri içe aktar.
3. `db.exe` ve `game.exe` dosyalarını `share/bin` altına, `qc.exe` dosyasını `share/locale/english/quest` altına koy. Quest dizininde `make.py` ile görevleri derle. Yerel çalışma dizininde `install.py` ile süreç klasörlerini oluştur ve DB ayarlarını yerel örneğe bağla.
4. `start.py` ile DB, auth ve CH1 süreçlerini aç. İstemciye sunucuyu aynı Windows bilgisayarındaki `127.0.0.1` üzerinden göster. Root paketinde farklı adres veya port varsa yeniden paketle. Yerel test hesabıyla giriş, karakter seçimi ve haritaya girişi sırayla doğrula.

Kurulum, SQL içe aktarımı ve oyun içi kabul henüz yapılmadı.
