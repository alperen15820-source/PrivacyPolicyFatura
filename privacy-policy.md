# Gizlilik Politikası — FaturaOkumaApp

**Son güncelleme:** 30 Nisan 2026

## 1. Genel Bilgiler

FaturaOkumaApp ("Uygulama"), Alperen Sezer tarafından geliştirilmiş ve sunulan, muhasebeciler ve serbest meslek erbabı için tasarlanmış bir mobil uygulamadır. Bu Gizlilik Politikası, uygulamanın hangi verileri topladığını, nasıl kullandığını ve koruduğunu açıklar.

## 2. Toplanan Veriler

### 2.1. Kullanıcı Hesabı Bilgileri
- E-posta adresi (Supabase Auth altyapısı üzerinden)
- Şifre (şifrelenmiş olarak saklanır, asla düz metin tutulmaz)

### 2.2. Uygulama İçi Veriler
- Müşteri bilgileri (ad, VKN/TCKN, kayıt türü)
- Fatura görselleri ve OCR çıktıları
- Z raporu görselleri ve metin verileri
- Hesap planı ve kategori eşlemeleri

### 2.3. Cihaz Bilgileri
- Cihaz modeli ve işletim sistemi versiyonu (hata raporlaması için)
- Uygulama performans metrikleri

## 3. Veri Kullanım Amaçları

Toplanan veriler yalnızca aşağıdaki amaçlarla kullanılır:

1. **Hizmet sağlama:** Fatura tarama, OCR işleme, veri saklama
2. **Hesap yönetimi:** Kullanıcı kimlik doğrulama
3. **Hata takibi:** Uygulama kararlılığını iyileştirme
4. **Yasal yükümlülükler:** Yasal taleplere uyum

## 4. Veri Saklama

- **Yerel saklama:** Veriler öncelikle cihazınızda SQLite veritabanında saklanır
- **Bulut yedekleme:** Supabase güvenli sunucularında (EU bölgesi) şifreli olarak yedeklenir
- **Saklama süresi:** Hesabınız aktif olduğu sürece veriler korunur. Hesap silindiğinde veriler 30 gün içinde tamamen silinir.

## 5. Üçüncü Taraf Hizmetleri

Uygulama aşağıdaki üçüncü taraf hizmetleri kullanır:

- **Supabase** (kimlik doğrulama ve veri yedekleme): https://supabase.com/privacy
- **Google Gemini API** (fatura OCR analizi): https://policies.google.com/privacy
- **Apple App Store / Google Play Store** (uygulama dağıtımı)

Fatura görselleriniz Gemini API'ye OCR analizi için gönderilir. Bu görseller Google'ın gizlilik politikasına tabidir ve Google tarafından eğitim verisi olarak kullanılmaz.

## 6. Veri Paylaşımı

Verileriniz **HİÇBİR ŞEKİLDE** üçüncü taraflara satılmaz veya pazarlama amaçlı paylaşılmaz. Veri paylaşımı yalnızca aşağıdaki durumlarda yapılır:

- Yasal zorunluluk halinde (mahkeme kararı, vb.)
- Açık kullanıcı izni ile
- Hizmet sağlayıcılarımızla (yukarıda listelenen) sınırlı şekilde

## 7. Kullanıcı Hakları (KVKK Madde 11)

KVKK kapsamında aşağıdaki haklara sahipsiniz:

- Kişisel verilerinizin işlenip işlenmediğini öğrenme
- İşlenmişse buna ilişkin bilgi talep etme
- Yurt içi/yurt dışına aktarılıp aktarılmadığını öğrenme
- Eksik/yanlış işlenmişse düzeltilmesini isteme
- KVKK'nın 7. maddesindeki şartlar çerçevesinde silinmesini isteme
- Bu hakların kullanılması nedeniyle uğranılan zararın giderilmesini talep etme

## 8. Veri Güvenliği

- Tüm veri iletimi TLS 1.3 ile şifrelenir
- Şifreler bcrypt ile hash'lenir
- Bulut sunucu erişimi multi-faktör doğrulama ile korunur
- Düzenli güvenlik denetimleri yapılır

## 9. Çocukların Gizliliği

Uygulama 18 yaş altı kullanıcılara yönelik değildir. 18 yaş altı kişilerden bilerek veri toplamayız.

## 10. Değişiklikler

Bu politika güncellenebilir. Önemli değişiklikler uygulama içi bildirim ile duyurulur. Güncel sürüm her zaman bu sayfada yayınlanır.

## 11. İletişim

Veri sahibi haklarınızı kullanmak veya sorularınız için:

**E-posta:** [destek e-postanız]
**Adres:** [yasal adresiniz]

---

© 2026 Alperen Sezer. Tüm hakları saklıdır.
