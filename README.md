# HakoPlayer APK

Android TV box ve telefonlar için IPTV oynatıcı — tek APK.

**Son sürüm: 2.4.0**

- Film detay paneli: özet, yıl, süre, tür, puan, yönetmen ve oyuncular; Devam et / Baştan başla
- Güncellemeler artık bu depodan da kontrol edilir

## İndir

**Downloader kodu: `9416154`**

[HakoPlayer.apk](https://github.com/smallsword82/hakoplayer-release/raw/main/HakoPlayer.apk)

### TV box'a Downloader ile kurulum

1. Box'ta Play Store'dan **Downloader** uygulamasını kurun.
2. Ayarlar › Güvenlik bölümünden Downloader'a "bilinmeyen kaynaklardan yükleme" izni verin.
3. Downloader'ın adres kutusuna **`9416154`** kodunu yazıp **Go**'ya basın.
   (Kod çalışmazsa tam adresi yazın: `https://github.com/smallsword82/hakoplayer-release/raw/main/HakoPlayer.apk`)

4. İnen dosyayı **Kur**.

Kurulduktan sonra HakoPlayer yeni sürümleri kendisi bulur ve günceller.

## İmza

İmza sertifikası SHA-256:
`85:96:44:89:83:D0:2A:53:5F:01:B4:B8:20:85:27:44:38:A2:4D:A6:3D:DB:56:43:3F:FF:3F:5E:EB:92:A6:A2`

"Paket mevcut bir paketle çakışıyor" hatası alırsanız eski sürümü tüm kullanıcılardan kaldırıp
(`adb shell pm uninstall com.hako.player`) tekrar kurun.
