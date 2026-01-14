# Sağlık Günlüğü (HealthDiary) Gizlilik Politikası

**Son Güncelleme:** 14 Ocak 2026

## 1. Giriş

Sağlık Günlüğü ("Biz", "Bizim", "Uygulama"), kullanıcıların sağlık verilerini takip etmelerine ve yönetmelerine olanak sağlayan bir mobil uygulamadır. Bu Gizlilik Politikası, uygulamamızı kullandığınızda topladığımız, kullandığımız, sakladığımız ve paylaştığımız bilgileri açıklamaktadır.

Bu politikayı dikkatlice okuyun. Uygulamayı kullanarak, bu politikada açıklanan uygulamaları kabul etmiş olursunuz.

## 2. Toplanan Bilgiler

### 2.1. Kişisel Bilgiler
Uygulamayı kullanırken aşağıdaki kişisel bilgileri toplayabiliriz:
- **Ad ve Soyad:** Profil oluştururken
- **E-posta Adresi:** (Opsiyonel) Hesap yönetimi için
- **Telefon Numarası:** (Opsiyonel) Acil durum iletişimi için

### 2.2. Sağlık Bilgileri
Uygulamanın temel işlevselliği için aşağıdaki sağlık verilerini toplarız:
- **Tansiyon Ölçümleri:** Sistolik, diyastolik değerler ve nabız
- **Kan Şekeri Ölçümleri:** Açlık ve tokluk kan şekeri değerleri
- **İlaç Takibi:** İlaç adları, dozajlar, alım zamanları ve ilaç logları
- **Sağlık Profili:** Kan grubu, kronik hastalıklar, alerjiler
- **Acil Durum Bilgileri:** Acil durum kişileri ve iletişim bilgileri

### 2.3. Kullanım Verileri
- **Cihaz Bilgileri:** Cihaz modeli, işletim sistemi versiyonu
- **Uygulama Kullanımı:** Crash raporları (Firebase Crashlytics aracılığıyla)
- **Konum Bilgisi:** (Sadece acil durumlarda) Acil durum mesajlarında konum paylaşımı için

### 2.4. Bağlı Kullanıcılar
Aile takibi özelliği kullanıldığında:
- Bağlı kullanıcıların temel bilgileri
- İzin seviyeleri (okuma/yazma)

## 3. Veri Saklama ve Güvenlik

### 3.1. Yerel Saklama
- Tüm sağlık verileriniz **cihazınızda yerel olarak** SQLite veritabanında saklanır
- Verileriniz **bulut sunucularına gönderilmez** (crash raporları hariç)
- Verileriniz tamamen **offline** çalışır

### 3.2. Güvenlik Önlemleri
- Verileriniz cihazınızda şifrelenmemiş olarak saklanır (cihaz güvenliği cihazınızın kilidi ile sağlanır)
- Uygulama, cihazınızın güvenlik ayarlarına bağlıdır
- **Önemli:** Cihazınızın ekran kilidini aktif tutmanızı öneririz

### 3.3. Veri Yedekleme
- Verileriniz otomatik olarak buluta yedeklenmez
- Cihaz değişikliği veya uygulama silinmesi durumunda verileriniz kaybolabilir
- Manuel yedekleme için rapor oluşturma özelliğini kullanabilirsiniz

## 4. Veri Kullanımı

Toplanan bilgiler aşağıdaki amaçlarla kullanılır:

### 4.1. Uygulama İşlevselliği
- Sağlık verilerinizi görüntüleme ve takip etme
- İlaç hatırlatıcıları ve bildirimler
- Grafik ve rapor oluşturma
- Aile üyeleriyle sağlık verilerini paylaşma (izin verildiğinde)

### 4.2. Hizmet İyileştirme
- Uygulama hatalarını tespit etme ve düzeltme (Firebase Crashlytics)
- Uygulama performansını izleme

### 4.3. Acil Durumlar
- Acil durum butonu kullanıldığında, belirlediğiniz acil durum kişilerine SMS ile konum ve sağlık bilgileri gönderilir
- Bu özellik sadece siz aktif olarak kullandığınızda çalışır

## 5. Veri Paylaşımı

### 5.1. Üçüncü Taraf Hizmetler
- **Firebase Crashlytics:** Sadece crash raporları ve teknik hata bilgileri (Google'ın gizlilik politikası geçerlidir)
- **SMS Servisleri:** Acil durum mesajları gönderilirken (cihazınızın SMS servisi kullanılır)

### 5.2. Veri Satışı
- **Hiçbir veriniz satılmaz veya reklam amaçlı kullanılmaz**
- Verileriniz üçüncü taraflarla pazarlama amaçlı paylaşılmaz

### 5.3. Aile Takibi
- Bağlı kullanıcılarla paylaştığınız veriler, sizin belirlediğiniz izin seviyelerine göre paylaşılır
- Paylaşımı istediğiniz zaman sonlandırabilirsiniz

## 6. İzinler

Uygulama aşağıdaki izinleri kullanır:

### 6.1. Gerekli İzinler
- **İnternet:** Crash raporlarını göndermek için
- **Vibrasyon:** Haptic feedback için

### 6.2. Opsiyonel İzinler
- **Konum:** Acil durum mesajlarında konum paylaşımı için (sadece acil durum butonu kullanıldığında)
- **SMS:** Acil durum mesajları göndermek için (sadece acil durum butonu kullanıldığında)

**Not:** Tüm izinler kullanıcı onayı ile alınır ve istediğiniz zaman cihaz ayarlarından iptal edebilirsiniz.

## 7. Kullanıcı Hakları

Avrupa Birliği Genel Veri Koruma Yönetmeliği (GDPR) ve diğer veri koruma yasaları kapsamında aşağıdaki haklara sahipsiniz:

### 7.1. Erişim Hakkı
- Toplanan tüm verilerinize uygulama içinden erişebilirsiniz
- Verilerinizi PDF veya CSV formatında dışa aktarabilirsiniz

### 7.2. Düzeltme Hakkı
- Profil bilgilerinizi ve sağlık verilerinizi uygulama içinden düzenleyebilirsiniz

### 7.3. Silme Hakkı
- Tüm verilerinizi uygulama içinden silebilirsiniz
- Uygulamayı silerek tüm verilerinizi cihazınızdan kaldırabilirsiniz

### 7.4. Veri Taşınabilirliği
- Verilerinizi rapor oluşturma özelliği ile dışa aktarabilirsiniz

## 8. Çocukların Gizliliği

Uygulamamız 13 yaş altındaki çocuklardan bilerek veri toplamaz. Eğer 13 yaş altında bir çocuğun bilgilerini topladığımızı fark edersek, bu bilgileri derhal sileriz.

## 9. Veri Saklama Süresi

- Verileriniz, uygulamayı kullandığınız sürece cihazınızda saklanır
- Uygulamayı sildiğinizde tüm veriler cihazınızdan kaldırılır
- Crash raporları Firebase'de sınırlı süre saklanır (Google'ın veri saklama politikasına tabidir)

## 10. Gizlilik Politikası Değişiklikleri

Bu Gizlilik Politikasını zaman zaman güncelleyebiliriz. Önemli değişiklikler yapıldığında:
- Uygulama içinde bildirim gönderebiliriz
- Bu sayfada "Son Güncelleme" tarihini güncelleyeceğiz

Değişikliklerden haberdar olmak için bu sayfayı periyodik olarak kontrol etmenizi öneririz.

## 11. Ülke Dışı Veri Transferi

- Crash raporları Google Firebase servislerine (ABD'de bulunan) gönderilir
- Diğer tüm veriler cihazınızda yerel olarak saklanır ve hiçbir ülke dışına transfer edilmez

## 12. İletişim

Gizlilik politikamız hakkında sorularınız, endişeleriniz veya talepleriniz için bizimle iletişime geçebilirsiniz:

**E-posta:** [ahmetakbekmez@gmail.com]

**Uygulama Adı:** Sağlık Günlüğü (HealthDiary)  
**Paket Adı:** com.mutfak.healthdiary

## 13. Yasal Uyarı

Bu uygulama tıbbi bir cihaz değildir ve tıbbi tavsiye, teşhis veya tedavi sağlamaz. Uygulama sadece sağlık verilerinizi takip etmenize yardımcı olmak için tasarlanmıştır. Tıbbi kararlar için mutlaka bir sağlık profesyoneline danışın.

## 14. Onay

Bu uygulamayı kullanarak, bu Gizlilik Politikasını okuduğunuzu, anladığınızı ve kabul ettiğinizi onaylarsınız.

---

**Not:** Bu gizlilik politikası Google Play Store gereksinimlerine uygun olarak hazırlanmıştır. Uygulamanın özelliklerine göre özelleştirilmiştir.
