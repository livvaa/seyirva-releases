<p align="center">
  <img src="screenshots/bilgi-bandi.jpg" width="720" alt="Seyirva — canlı yayın ve bilgi bandı" />
</p>

<h1 align="center">Seyirva</h1>

<p align="center">
  Google TV · Android TV · Tablet · Telefon için ücretsiz canlı yayın uygulaması
</p>

<p align="center">
  <a href="https://github.com/livvaa/seyirva-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/livvaa/seyirva-releases?style=for-the-badge&label=İndir&color=dca43e" alt="Son sürüm" />
  </a>
</p>

---

## Nedir?

**Seyirva**, Google TV, Android TV kutuları, tablet ve telefonlarda çalışan bir canlı TV ve kamera yayın uygulamasıdır. Hiçbir video veya yayın barındırmaz; yalnızca [iptv-org](https://github.com/iptv-org/iptv) tarafından toplanan kamuya açık yayın bağlantılarını ve kullanıcının kendi eklediği listeleri oynatır.

Tek bir APK tüm cihazlarda çalışır: televizyonda kumandayla, tablet ve telefonda dokunmatik kontrollerle.

## Öne Çıkan Özellikler

| Özellik | Açıklama |
|---|---|
| 📺 **Dünyanın her yerinden kanallar** | iptv-org'un ülke ülke derlediği canlı TV kanalları |
| 📷 **Canlı kameralar** | Trafik, sahil ve şehir kameraları ("Yayın Türü" ayarından) |
| ➕ **Kendi Kanallarım** | m3u listesi, tek kanal veya Xtream hesabı ekleme. TV'de QR kodla telefondan, tablet ve telefonda doğrudan uygulamadan |
| 🔗 **Akıllı birleştirme** | Listede olan bir kanalı kendi adresinizle eklerseniz ayrı kanal oluşmaz; adresiniz o kanalın öncelikli kaynağı olur |
| 📋 **Program rehberi (EPG)** | Şimdi ve sonra yayınlanacak programlar, tüm kanallar için zaman çizelgesi |
| 🔢 **TKGS kanal sırası** | Türkiye kanalları Türksat'ın resmî sırasıyla numaralanır |
| 🛰️ **Uydu / karasal yayınlar** | Tuner'lı televizyonlarda DVB kanalları da aynı listede; internet giderse yayın uydudan devam eder |
| 🔄 **Otomatik sunucu geçişi** | Yayın kesilirse alternatif sunucuya geçilir; kırmızı tuşla kaynak elle de değiştirilebilir |
| ⏭️ **Çalışmayan kanalları atla** | İsteğe bağlı: kanal değiştirirken yayını olmayan kanallar atlanır |
| 🔔 **Oynatma bildirimleri** | Çözünürlük, ses ve altyazı değişimleri sağ üstte sade bir bildirimle gösterilir |
| 📊 **Meraklısına** | Çözünürlük, kare hızı, bit hızı ve kodek bilgileri ekranın köşesinde |
| 🏠 **Google TV entegrasyonu** | Ana ekranda "Şimdi Yayında" ve "İzlemeye devam et" kartları |
| 🌈 **Çevresel ışıklandırma** | Telefon ve tablette yayının rengi ekranın boş alanlarına yayılır (varsayılan açık) |
| ⬆️ **Otomatik güncelleme** | Yeni sürüm arka planda indirilir, açılışta kurulur |

## Ekran Görüntüleri

<p align="center">
  <img src="screenshots/kanal-listesi.jpg" width="400" alt="Kanal listesi" />
  <img src="screenshots/program-rehberi.jpg" width="400" alt="Program rehberi" />
</p>
<p align="center">
  <img src="screenshots/ayarlar.jpg" width="400" alt="Ayarlar" />
  <img src="screenshots/bilgi-bandi.jpg" width="400" alt="Bilgi bandı" />
</p>

## Kurulum

### 1. APK'yı İndir

[**Releases**](https://github.com/livvaa/seyirva-releases/releases/latest) sayfasından en son sürümün `app-release.apk` dosyasını indirin.

Televizyonda **Downloader** uygulaması kullanıyorsanız, Seyirva'nın Ayarlar ekranındaki **Downloader kodu** ile başka bir cihaza da kolayca kurabilirsiniz.

### 2. Cihaza Yükle

#### Google TV / Android TV Kutusu
1. APK'yı Downloader ile indirin, ya da USB belleğe kopyalayın veya **Send Files to TV** gibi bir uygulamayla cihaza gönderin.
2. Bir dosya yöneticisi ile APK'yı açın.
3. İlk seferde "Bilinmeyen uygulamalara izin ver" istenir; izni açın.
4. Kurulumu tamamlayın.

#### Tablet / Telefon
1. APK'yı doğrudan tarayıcıdan indirin.
2. Bildirim çubuğundan veya dosya yöneticisinden açın.
3. Gerekirse "Bilinmeyen kaynaklara izin ver" seçeneğini açın.
4. Kurulumu tamamlayın.

### 3. Kullanmaya Başla

İlk açılışta ülke seçimi yapın; uygulama o ülkedeki kanalları yükler ve yayın başlar.

## Kumanda Kullanımı (TV)

| Tuş | İşlev |
|---|---|
| ◀ Sol | Kanal listesini aç (bilgi bandı açıkken geri sar) |
| ▶ Sağ | Ayarları aç (bilgi bandı açıkken ileri sar) |
| ▲▼ Yukarı/Aşağı, CH+/CH− | Kanal değiştir |
| OK | Bilgi bandı; bant açıkken kanal listesi |
| Geri | Menüyü kapat |
| GUIDE | Program rehberi |
| 🔴 Kırmızı | Yayın kaynağını değiştir |
| 🟢 Yeşil | Ses ve altyazı seçimi |
| 🟡 Sarı | Program rehberi |
| 🔵 Mavi | Canlı yayına dön |

Kanal listesindeyken ◀ ▶ kategoriler arasında geçer; rakam tuşlarıyla kanal numarası doğrudan yazılabilir.

## Dokunmatik Kullanım (Tablet / Telefon)

| Hareket | İşlev |
|---|---|
| Sağa kaydır | Kanal listesini aç |
| Sola kaydır | Ayarları aç |
| Yukarı/Aşağı kaydır | Kanal değiştir |
| Dokun | Bilgi bandı |

## Kendi Kanallarım

Ayarlar → **Kendi Kanallarım** bölümünden kendi yayınlarınızı ekleyebilirsiniz:

- **m3u listesi:** Dosya ya da bağlantı. `tvg-country` ya da grup adındaki ülke önekinden ("TR | Ulusal") kanalın ülkesi bulunur; ülkesi bulunamayanlar "Kendi Kanallarım" grubunda listelenir.
- **Tek kanal:** Ad ve yayın adresi.
- **Xtream (beta):** Sunucu, kullanıcı adı ve şifre.

Televizyonda ekrandaki QR kodu telefonla okutun; açılan sayfadan gönderdikleriniz aynı ağ üzerinden doğrudan TV'ye gelir. Tablet ve telefonda form uygulamanın içindedir.

## Güncelleme

Seyirva kendi kendini günceller:

1. Açılışta yeni sürüm olup olmadığını kontrol eder.
2. Varsa APK'yı arka planda indirir.
3. Kurulum ekranını gösterir.

Güncelleme zorunludur: yan yüklenen bir uygulamada atlanabilen güncelleme pratikte hiç kurulmuyor. Elle denetlemek için Ayarlar → **Sürüm**.

## Sorun Giderme

| Sorun | Çözüm |
|---|---|
| "Paket çakışması" hatası | Uygulamayı kaldırıp yeniden kurun (imza değişikliği) |
| Kanal açılmıyor | Kırmızı tuşla başka kaynağı deneyin ya da başka kanala geçip tekrar deneyin; yayın kaynağı geçici olarak çökebilir |
| Güncelleme kurulamıyor | Ayarlar → Uygulamalar → Seyirva → "Bilinmeyen uygulamalara izin ver" |
| 1.1.1 kurulu ve güncelleme gelmiyor | 1.1.1 yanlış anahtarla imzalanmıştı ve geri çekildi. Uygulamayı kaldırıp Releases'teki en son sürümü kurun; sonraki güncellemeler yine kendiliğinden gelir |

## Yasal Uyarı

Seyirva hiçbir video veya yayın barındırmaz. Tüm yayınlar ve içerik hakları ilgili hak sahiplerine aittir. Uygulama yalnızca kamuya açık kaynaklardan toplanan bağlantıları ve kullanıcının kendi eklediği adresleri oynatır.

---

<details>
<summary><strong>Geliştirici Notları</strong></summary>

### update.json

Bu depodaki `update.json` güncelleme bildirimidir. Uygulama ayrıca bu deponun son
release'ini (`releases/latest`) okur ve sürüm kodunu etiketten çıkarır
(`v1.6.2` → `10602`). İkisi her zaman aynı sürümü göstermelidir.

| Alan | Anlamı |
|---|---|
| `versionCode` | Yüklü sürümden büyükse güncelleme indirilir |
| `versionName` | Kurulum ekranında gösterilir |
| `apkUrl` | APK'nın doğrudan HTTPS adresi (release dosyası) |
| `sizeBytes` | İndirilen dosya bu boyutta değilse kurulum reddedilir |
| `notes` | Kurulum ekranında gösterilen değişiklik notu |
| `mandatory` | `true` ise açılışta kurulum ekranı zorunlu gelir |
| `version`, `releaseNotes` | Eski sürümler için aynı bilgiler |

### Yeni sürüm yayınlama

GitHub Actions şu an faturalama nedeniyle çalışmıyor; sürümler elle yayınlanıyor:

1. Kaynak deposunda (`livvaa/seyirva`) `versionCode` / `versionName`'i artırın ve
   `assembleRelease` ile imzalı APK üretin.
2. `apksigner verify --print-certs` ile imza sertifikasının aşağıdaki SHA-256 olduğunu doğrulayın.
3. `gh release create vX.Y.Z app-release.apk -R livvaa/seyirva-releases` ile release açın.
4. `update.json`'u (sürüm, `apkUrl`, `sizeBytes`, notlar) ve `app-release.apk`'yı bu depoya gönderin.

Release yayınlandığı anda güncelleme tüm cihazlara gider.

### Bu depodaki workflow'lar

Actions çalışmadığı sürece aşağıdakiler de çalışmaz; kontrolleri elle yapın.

| Workflow | Ne yapar |
|---|---|
| **update.json doğrulama** | `update.json` her değiştiğinde ve her gün, manifest'in gösterdiği APK'yı indirir; adresi, boyutu ve imza sertifikasını kontrol eder |
| **Bozuk sürümü kaldır** | Elle çalıştırılır; verilen etiketin release'ini ve etiketini siler. `update.json` o sürümü gösteriyorsa reddeder |

### İmza: en kritik kural

Yayınlanan her APK **aynı** anahtarla imzalanmalıdır:

```
SHA-256  CE:1F:1D:F5:D0:91:6D:8F:04:9C:FD:62:0F:1C:21:61:
         D1:98:E8:92:66:98:0D:7D:53:E6:F4:B4:FC:1A:59:EA
```

İmza değişirse Android güncellemeyi "paket çakışması" diyerek reddeder ve kullanıcının
uygulamayı elle kaldırıp yeniden kurması gerekir. Uygulama bu durumu kendisi fark edip
açıklar, ama düzeltemez.

Sürüm 1.1.1 tam olarak bu yüzden geri çekildi: yayınlanan dosya `app-debug.apk` idi,
yani **debug anahtarıyla** imzalıydı (`CN=Android Debug`), üstelik `update.json` hiç var
olmayan bir `Seyirva-1.1.1.apk` adresini gösteriyordu.

</details>
