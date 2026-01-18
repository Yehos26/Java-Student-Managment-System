# Test Dokümantasyonu

Bu proje Java Test dersi kapsamında hazırlanmıştır ve 5 farklı test türü içermektedir.

## Test Türleri

### 1. Unit Test (Birim Test) ✅
**Konum:** `src/test/java/com/example/studentManagment/service/` ve `repository/`

**Açıklama:** Her bir metodun tek başına doğru çalıştığını test eder.

**Test Dosyaları:**
- `StudentServiceTest.java` - Service katmanı birim testleri
- `StudentRepositoryTest.java` - Repository katmanı birim testleri

**Test Senaryoları:**
- Öğrenci listeleme
- ID ile öğrenci bulma
- Öğrenci kaydetme
- Öğrenci güncelleme
- Öğrenci silme
- Boş liste durumu

### 2. Integration Test (Entegrasyon Testi) ✅
**Konum:** `src/test/java/com/example/studentManagment/controller/`

**Açıklama:** Controller ve Service katmanlarının birlikte çalışmasını test eder.

**Test Dosyası:**
- `StudentControllerIntegrationTest.java`

**Test Senaryoları:**
- HTTP endpoint'lerinin doğru çalışması
- View'ların doğru render edilmesi
- Model attribute'ların doğru set edilmesi
- CRUD işlemlerinin HTTP üzerinden çalışması

### 3. UI Test (Arayüz Testi) ✅
**Konum:** `src/test/java/com/example/studentManagment/ui/`

**Açıklama:** Kullanıcı arayüzünün doğru çalıştığını Selenium WebDriver ile test eder.

**Test Dosyası:**
- `StudentUITest.java`

**Test Senaryoları:**
- Sayfa yüklenme kontrolü
- Form alanlarının varlığı
- Tablo görüntüleme
- Form validasyonu
- Bootstrap CSS yüklenme
- Responsive tasarım kontrolü

**Gereksinimler:**
- Chrome browser
- ChromeDriver (WebDriverManager otomatik yükler)

### 4. Regression Test (Regresyon Testi) ✅
**Konum:** `src/test/java/com/example/studentManagment/regression/`

**Açıklama:** Daha önce çalışan özelliklerin hala çalıştığını test eder. Yeni değişikliklerin mevcut fonksiyonları bozmadığını doğrular.

**Test Dosyası:**
- `StudentRegressionTest.java`

**Test Senaryoları:**
- CRUD işlemlerinin hala çalışması
- Email benzersizliği kontrolü
- Boş liste durumu
- Güncelleme işleminin diğer kayıtları etkilememesi
- Silme işleminin diğer kayıtları etkilememesi
- Büyük veri seti ile performans

### 5. End-to-End Test (Uçtan Uca Test) ✅
**Konum:** `src/test/java/com/example/studentManagment/e2e/`

**Açıklama:** Tüm sistemin baştan sona çalıştığını test eder. Kullanıcı senaryolarını simüle eder.

**Test Dosyası:**
- `StudentE2ETest.java`

**Test Senaryoları:**
- Yeni öğrenci ekleme ve listeleme senaryosu
- Öğrenci düzenleme senaryosu
- Öğrenci silme senaryosu
- Tam CRUD işlem akışı
- Boş liste durumu

## Testleri Çalıştırma

### Tüm Testleri Çalıştırma
```bash
mvnw.cmd test
```

### Belirli Bir Test Türünü Çalıştırma

#### Unit Testler
```bash
mvnw.cmd test -Dtest=StudentServiceTest
mvnw.cmd test -Dtest=StudentRepositoryTest
```

#### Integration Testler
```bash
mvnw.cmd test -Dtest=StudentControllerIntegrationTest
```

#### UI Testler
```bash
mvnw.cmd test -Dtest=StudentUITest
```

#### Regression Testler
```bash
mvnw.cmd test -Dtest=StudentRegressionTest
```

#### End-to-End Testler
```bash
mvnw.cmd test -Dtest=StudentE2ETest
```

### Belirli Bir Test Metodunu Çalıştırma
```bash
mvnw.cmd test -Dtest=StudentServiceTest#testFindAllStudents
```

## Test Yapılandırması

Testler için ayrı bir yapılandırma dosyası kullanılmaktadır:
- `src/test/resources/application-test.properties`

Bu dosya H2 in-memory veritabanı kullanır ve test ortamı için optimize edilmiştir.

## Test Kapsamı

- ✅ Service katmanı testleri
- ✅ Repository katmanı testleri
- ✅ Controller katmanı testleri
- ✅ UI testleri (Selenium)
- ✅ Regression testleri
- ✅ End-to-End testleri

## Notlar

- UI ve E2E testleri için Chrome browser gereklidir
- Testler headless modda çalışır (görsel browser açılmaz)
- Tüm testler transaction içinde çalışır, veritabanı değişiklikleri rollback edilir
- Test verileri her test öncesi temizlenir

## Test Sonuçları

Test sonuçları `target/surefire-reports/` klasöründe HTML formatında oluşturulur.

```bash
# Test raporunu görüntüleme
start target/surefire-reports/index.html
```
