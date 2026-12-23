# iptv-oynatici
# IPTV Oynatıcı — Android TV (Beta)

**Android TV** ve **Google TV** için özel olarak tasarlanmış, kumanda (D-Pad) odaklı, hızlı ve modern **Obsidian Cinema** arayüzlü IPTV oynatıcı.

> **Not:** Bu uygulama yalnızca bir medya oynatıcıdır. Herhangi bir kanal, film, dizi veya oynatma listesi içermez; kendi yasal M3U oynatma listenizi ekleyerek kullanabilirsiniz.

---

## İndirme

En güncel beta sürümünü sağdaki **[Releases](../../releases)** bölümünden indirebilirsiniz:

- **Dosya:** `IPTV-Oynatici-v1.0.0-beta.1.apk`
- **Downloader Kısa Kodu:** `4644975`
- **Minimum Android Sürümü:** Android 7.0+ (Android TV / Google TV)

---

## Öne Çıkan Özellikler

- **Sinematik Android TV Arayüzü:** Karanlık Obsidian Glass tasarım, yüksek kontrastlı kumanda odağı ve akıcı gezinme.
- **Akıllı İçerik Ayrıştırma:** Canlı Kanallar, Filmler ve Diziler otomatik ayrıştırılır; diziler sezon ve bölüm bazlı gruplanır.
- **Gelişmiş Oynatıcı (Media3 + FFmpeg):** 4K / HDR yayın desteği, donanım + yazılım ses çözücü (EAC3 / AC3 / DTS / AAC), çoklu ses ve altyazı seçici, ekran oranı ve oynatma hızı ayarları.
- **Özelleştirilebilir Altyazı Görünümü:** Ayarlar içinden canlı önizlemeli boyut, renk ve arka plan/gölge özelleştirmesi (veya Android TV cihaz ayarlarını kullanma).
- **Kaldığın Yerden Devam Et:** Film ve dizilerde kaldığınız süre otomatik kaydedilir; ana ekrandan yatay kaydırarak hemen devam edebilirsiniz.
- **Çoklu Liste ve İsimlendirme:** Birden fazla M3U listesi kaydedebilir, özel isim verebilir ve aralarında hızla geçiş yapabilirsiniz.
- **Hızlı Açılış:** İkili önbellek (binary cache) sayesinde büyük listeler bile saniyeler içinde açılır.

---

## Android TV'ye Nasıl Kurulur?

### Yöntem 1: Downloader Uygulaması ile (En Kolay)
1. Android TV'nizde Google Play Store'dan **Downloader by AFTVnews** uygulamasını açın.
2. TV ayarlarından *Ayarlar → Uygulamalar → Güvenlik ve Kısıtlamalar → Bilinmeyen Kaynaklar* bölümünden **Downloader** için izin verin.
3. Downloader adres çubuğuna **`6780848`** kodunu yazıp **Go** tuşuna basın.
4. İndirme bitince **Yükle** seçeneğine tıklayın.

### Yöntem 2: USB Bellek veya "Send Files to TV" ile
1. Güncel `.apk` dosyasını bilgisayarınıza veya telefonunuza indirin.
2. USB bellek veya **Send Files to TV** uygulamasıyla TV'ye aktarın ve bir dosya yöneticisi ile kurun.

---

## Kumanda Kısayolları

| Tuş | İşlev |
|---|---|
| **OK / Orta Tuş** | İçeriği oynat / Oynatıcı kontrollerini aç |
| **Uzun OK** *(veya Menü)* | Favorilere ekle / çıkar *(İzlemeye Devam Et ekranında listeden kaldır)* |
| **Sağ / Sol** *(Oynatıcıda)* | Film ve dizilerde 10 sn ileri / geri sar *(basılı tutarak hızlı sarma)* |
| **CH+ / CH-** *(Canlı TV)* | Sonraki / önceki canlı kanala geç |
| **Geri Tuşu** | Grid görünümünden sol kategori listesine dön; tekrar basınca ana ekrana çık |

---

## Hata Bildirimi ve Geri Bildirim

Bu bir **Beta** sürümdür. Karşılaştığınız hataları veya önerilerinizi **[Issues](../../issues)** bölümünden paylaşabilirsiniz. Hata bildirirken şunları yazmanız çözümü çok hızlandırır:

- TV / Cihaz modeli (ör. Sony Bravia, Mi Box, Chromecast Google TV)
- Hatanın nerede oluştuğu (Canlı TV, Film, Dizi, Oynatıcı vb.)
- Mümkünse kısa bir ekran görüntüsü veya adım adım nasıl tekrarlandığı
