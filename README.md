<div align="center">

# Şantiye Takip

### Mekanik Tesisat Şantiye Yönetim Uygulaması

**Borulama | VRV | Sıhhi Tesisat | HVAC | Pompa Daireleri**

Şantiyenizin imalat durumunu anlık takip edin, saha ekibinizden veri toplayın ve profesyonel PDF raporları saniyeler içinde oluşturun.

[![App Store](https://img.shields.io/badge/App%20Store-İndir-blue?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/id6757112307)
[![iOS 17+](https://img.shields.io/badge/iOS-17%2B-black?style=for-the-badge&logo=apple)](https://www.apple.com/ios/)
[![Swift](https://img.shields.io/badge/Swift-5.0-orange?style=for-the-badge&logo=swift&logoColor=white)](https://swift.org)
[![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)

</div>

---

## Neden Şantiye Takip?

| Sorun | Çözüm |
|-------|-------|
| "Bu projede ne kadar boru döşendi?" | Anlık ilerleme yüzdesi ve metraj takibi |
| "Saha ekibi ne yaptı bugün?" | Günlük veri girişi + fotoğraf desteği |
| "Müşteriye rapor lazım, acil!" | Tek tuşla profesyonel PDF rapor |
| "Hangi proje ne durumda?" | Tüm projeleri tek ekranda karşılaştırma |
| "Sahadan veri alamıyorum" | Saha ekibine özel mobil giriş paneli |

---

## Ekran Görüntüleri

<div align="center">
<table>
<tr>
<td align="center"><img src="screenshots/giris-ekrani.png" width="200"/><br/><b>Giriş Ekranı</b></td>
<td align="center"><img src="screenshots/projeler.png" width="200"/><br/><b>Proje Yönetimi</b></td>
<td align="center"><img src="screenshots/proje-duzenle.png" width="200"/><br/><b>Proje Detayları</b></td>
</tr>
<tr>
<td align="center"><img src="screenshots/ilerleme-detay.png" width="200"/><br/><b>İlerleme Takibi</b></td>
<td align="center"><img src="screenshots/rapor-olustur.png" width="200"/><br/><b>Rapor Oluşturma</b></td>
<td align="center"><img src="screenshots/pdf-rapor.png" width="200"/><br/><b>PDF Rapor</b></td>
</tr>
</table>
</div>

---

## Nasıl Kullanılır?

Uygulamayı ilk kez kullanacaklar için adım adım rehber:

### Adım 1: Hesap Oluşturma ve Giriş

```
📱 App Store'dan "Şantiye Takip" uygulamasını indirin
👤 "Üye Ol" butonuna tıklayarak kurumsal bilgilerinizle kayıt olun
✅ Admin onayından sonra hesabınız aktif olur
🔑 E-posta ve şifrenizle giriş yapın
```

> **Rol Yapısı:** Uygulama hiyerarşik bir yapıya sahiptir. Üstten alta: **Admin** → **Yönetici** → **Saha Ekibi**. Her rol farklı yetkilere sahiptir.

### Adım 2: Kullanıcı Oluşturma (Admin)

Admin olarak giriş yaptıktan sonra saha ekibinizi sisteme ekleyin:

1. **Kullanıcılar** sekmesine gidin
2. Sağ alttaki **+** butonuna tıklayın
3. Kullanıcı bilgilerini doldurun:
   - Ad, Soyad, E-posta, Şifre
   - **Rol seçimi:** Yönetici, Saha Ekibi veya Veri Girişi
4. **Kaydet** butonuna basın

> **Not:** Eklediğiniz kullanıcılar hemen aktif olur ve giriş yapabilir.

### Adım 3: Proje Oluşturma (Admin)

Takip etmek istediğiniz şantiye projelerini ekleyin:

1. **Projeler** sekmesine gidin
2. Sağ alttaki **+** butonuna tıklayın
3. Proje bilgilerini girin:
   - **Proje Adı** (örn: "Ecopol/Yigitoglu")
   - **Sorumlu Kişi**
   - **Boru Tipleri:** DN15'ten DN600'e kadar hedef metrajları girin
4. İhtiyaca göre ek kategorileri açın:

| Kategori | Açıklama |
|----------|----------|
| **Çelik Borular** | DN15 - DN600 arası tüm çaplar |
| **HVAC Kanalları** | Havalandırma kanal alanı (m²) |
| **VRV Sistemi** | İç/dış ünite, bakır boru, drenaj |
| **Sıhhi Tesisat** | PPRC, PVC, HDPE borular + armatürler |
| **Ekipmanlar** | Fan, Hidrofor, Kompresör |
| **Pompa Daireleri** | Isıtma, Soğutma, Yangın |
| **Özel Kalemler** | 3 adede kadar özel tanımlı kategori |

5. **Kaydet** butonuna basın

<div align="center">
<img src="screenshots/proje-duzenle.png" width="280"/>
<p><i>Proje düzenleme ekranı — tüm kategoriler tek sayfada</i></p>
</div>

### Adım 4: Projeye Kullanıcı Atama

1. Oluşturduğunuz projede **Düzenle** butonuna tıklayın
2. **Atanan Kullanıcılar** bölümünden saha ekibini seçin
3. Kaydedin — atanan kullanıcılar artık bu projeye veri girebilir

### Adım 5: Sahadan Veri Girişi (Saha Ekibi)

Saha ekibi kendi hesabıyla giriş yaparak günlük imalat verilerini girer:

1. Atanan projeyi seçin
2. **Veri Girişi** ekranında günlük yapılan metrajları girin:
   - Her boru çapı için yapılan metre
   - Ekipman montaj adetleri
   - Pompa dairesi durumu
3. İsterseniz **fotoğraf** ekleyin (kamera veya galeri)
4. **Gönder** butonuna basın

> **Önemli:** Girilen veriler otomatik olarak kümülatif toplanır. Yani her gün sadece o gün yapılanı girersiniz, sistem toplam ilerlemeyi hesaplar.

### Adım 6: İlerleme Takibi (Admin / Yönetici)

<div align="center">
<img src="screenshots/rapor-olustur.png" width="280"/>
<p><i>Proje ilerleme özeti — anlık yüzde ve metraj bilgisi</i></p>
</div>

Admin panelinden tüm projelerin durumunu takip edin:

- **İlerleme** sekmesinde tüm projeleri karşılaştırın
- Her projenin **kategori bazlı** ilerleme yüzdesini görün
- **Grafikler** ile görsel karşılaştırma yapın (bar chart + donut chart)
- Adam-saat bazlı **ağırlıklı ilerleme** hesaplaması

> **İlerleme Hesaplama:** Sistem, her boru çapının adam-saat karşılığını hesaplar ve oransal ağırlık verir. Örneğin DN300 borunun 1 metresi, DN25'in 1 metresinden 6.5 kat daha ağır sayılır — çünkü gerçek iş yükü o kadar fazladır.

### Adım 7: PDF Rapor Oluşturma

Müşteriye veya yönetime sunmak için profesyonel PDF raporları oluşturun:

1. **Raporlar** sekmesine gidin
2. Rapor almak istediğiniz **projeyi seçin**
3. Proje özeti ekranda gösterilir (ilerleme %, toplam metraj)
4. **PDF Oluştur** butonuna basın
5. Rapor önizlemesi açılır:
   - Genel ilerleme yüzdesi
   - Kategori bazlı detaylı metraj tablosu
   - Her boru çapı için: Yapılan / Hedef / İlerleme %
6. **Paylaş** ile WhatsApp, e-posta veya dosya olarak gönderin
7. **Kaydet** ile cihazınıza indirin

<div align="center">
<img src="screenshots/pdf-rapor.png" width="280"/>
<p><i>PDF rapor — detaylı metraj tablosu ile profesyonel çıktı</i></p>
</div>

---

## Özellikler

### Temel Özellikler
- Çoklu proje yönetimi
- Rol tabanlı erişim kontrolü (Admin, Yönetici, Saha Ekibi)
- Günlük veri girişi ve fotoğraf desteği
- Kümülatif ilerleme takibi
- Adam-saat bazlı ağırlıklı ilerleme hesaplama
- Profesyonel PDF rapor oluşturma
- Push bildirimler

### Gelişmiş Özellikler
- Proje Grupları (PG) ile görev yönetimi
- SwiftUI Charts ile görsel grafikler
- Deep linking — bildirime tıklayınca ilgili sayfaya yönlendirme
- iPad optimizasyonu (sidebar navigasyon)
- Ana ekran widget'ı ile hızlı bakış
- Uygulama içi abonelik sistemi

### Takip Edilen Kategoriler

| Kategori | Detay |
|----------|-------|
| **Çelik Borular** | DN15, DN20, DN25, DN32, DN40, DN50, DN65, DN80, DN100, DN125, DN150, DN200, DN250, DN300, DN350, DN400, DN450, DN500, DN550, DN600 |
| **HVAC** | Kanal alanı (m²) |
| **VRV** | İç/dış ünite, bakır borular (1/4" - 1-5/8"), drenaj boruları |
| **Sıhhi Tesisat** | PPRC (Ø20-Ø75), PVC (Ø50-Ø150), HDPE (Ø63-Ø300), armatürler |
| **Ekipmanlar** | Fan, Hidrofor, Kompresör |
| **Pompa Daireleri** | Isıtma, Soğutma, Yangın |
| **Özel Kalemler** | 3 adede kadar kullanıcı tanımlı |

---

## Kullanıcı Rolleri

| Rol | Ne Yapabilir? |
|-----|---------------|
| **Admin** | Kullanıcı ekle/sil, proje oluştur, tüm verileri gör, rapor al, ayarları yönet |
| **Yönetici** | Atanan projeleri yönet, ilerleme takibi, rapor al |
| **Saha Ekibi** | Günlük veri girişi, fotoğraf yükleme, görev tamamlama |
| **Proje Grubu** | PG görevlerini görüntüle ve tamamla |

---

## Teknik Bilgiler

| | |
|---|---|
| **Platform** | iOS 17+ |
| **Dil** | Swift 5.0, SwiftUI |
| **Backend** | Firebase (Auth, Firestore, Storage, Cloud Functions, Messaging) |
| **Mimari** | MVVM |
| **Proje Boyutu** | 56 Swift dosyası, ~30.500 satır kod |

---

## İletişim

Sorularınız veya önerileriniz için:

- **App Store:** [Şantiye Takip](https://apps.apple.com/tr/app/id6757112307)

---

<div align="center">

**Şantiye Takip** ile projelerinizi kontrol altında tutun.

*Mekanik tesisat sektörü için geliştirilmiştir.*

</div>
