# Student Management System - Test Documentation

## Overview

Bu proje, 5 farklı test seviyesi ile kapsamlı bir test suite'i içermektedir. Tüm testler JUnit 5, Mockito, Spring Boot Test ve Selenium WebDriver kullanılarak yazılmıştır.

## Test Seviyeleri

### 1. Unit Tests (Birim Testleri)

**Hedef:** `StudentServiceImpl` ve `StudentRepository`

**Konum:** 
- `src/test/java/com/example/studentManagment/service/StudentServiceTest.java`
- `src/test/java/com/example/studentManagment/repository/StudentRepositoryTest.java`

**Strateji:**
- Service testleri: `@ExtendWith(MockitoExtension.class)` kullanır, Repository mock'lanır
- Repository testleri: `@DataJpaTest` kullanır, H2 in-memory database ile çalışır

**Test Senaryoları:**
- CRUD işlemleri (Create, Read, Update, Delete)
- Custom JPQL `searchStudents` query testi
- Exception handling testleri
- Edge case'ler (boş liste, null değerler, vb.)

### 2. Integration Tests (Entegrasyon Testleri)

**Hedef:** `StudentController` ve Service layer etkileşimi

**Konum:** `src/test/java/com/example/studentManagment/controller/StudentControllerIntegrationTest.java`

**Strateji:** `@WebMvcTest(StudentController.class)` kullanır, Service layer mock'lanır

**Test Senaryoları:**
- HTTP GET/POST istekleri (`MockMvc` ile)
- View name doğrulama
- Model attribute kontrolü
- PRG (Post-Redirect-Get) pattern doğrulama
- Arama fonksiyonu testi

### 3. UI Tests (Kullanıcı Arayüzü Testleri)

**Hedef:** Thymeleaf HTML sayfaları

**Konum:** `src/test/java/com/example/studentManagment/ui/StudentUITest.java`

**Strateji:** Selenium WebDriver (Chrome, headless mode) ile `@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)`

**Test Senaryoları:**
- Page title kontrolü
- "Yeni Öğrenci Ekle" butonu varlığı
- Form input field'larının varlığı (studentNumber dahil)
- Bootstrap CSS yükleme kontrolü
- Responsive tasarım kontrolü
- Arama çubuğu varlığı

### 4. End-to-End (E2E) Tests

**Hedef:** Tam kullanıcı akışı (Browser → Controller → Service → Repository → Database)

**Konum:** `src/test/java/com/example/studentManagment/e2e/StudentE2ETest.java`

**Strateji:** Selenium WebDriver ile gerçek Spring context

**Test Senaryoları:**
- Yeni öğrenci ekleme ve listeleme (öğrenci numarası dahil)
- Öğrenci düzenleme
- Öğrenci silme
- Tam CRUD işlem akışı
- Arama fonksiyonu (ad, email, öğrenci numarası ile)
- Arama sonuçlarını temizleme
- Boş liste durumu

### 5. Regression Tests (Regresyon Testleri)

**Hedef:** Critical "Happy Path" testleri

**Konum:** 
- `src/test/java/com/example/studentManagment/regression/StudentRegressionTest.java`
- `src/test/java/com/example/studentManagment/StudentRegressionTestSuite.java`

**Strateji:** JUnit Tags (`@Tag("regression")`) ile gruplandırılmış testler

**Test Senaryoları:**
- CRUD işlemlerinin hala çalıştığını doğrulama
- Email benzersizliği kontrolü
- Boş liste durumu
- Güncelleme/silme işlemlerinin diğer kayıtları etkilemediğini doğrulama
- Büyük veri seti ile performans testi

## Test Konfigürasyonu

### application-test.properties

**Konum:** `src/test/resources/application-test.properties`

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=false
```

### JaCoCo Code Coverage Plugin

**Konum:** `pom.xml`

JaCoCo plugin'i otomatik olarak:
- Test çalıştırma sırasında coverage verilerini toplar
- XML ve HTML raporları oluşturur
- %80 coverage threshold kontrolü yapar

**Raporlar:**
- HTML: `target/site/jacoco/index.html`
- XML: `target/site/jacoco/jacoco.xml`

## Test Çalıştırma

### Tüm Testleri Çalıştırma

```bash
mvn clean test
```

### Sadece Unit Testleri

```bash
mvn test -Dtest=StudentServiceTest,StudentRepositoryTest
```

### Sadece Integration Testleri

```bash
mvn test -Dtest=StudentControllerIntegrationTest
```

### Sadece UI Testleri

```bash
mvn test -Dtest=StudentUITest
```

### Sadece E2E Testleri

```bash
mvn test -Dtest=StudentE2ETest
```

### Sadece Regression Testleri

```bash
# Yöntem 1: Tag ile
mvn test -Dgroups=regression

# Yöntem 2: Test Suite ile
mvn test -Dtest=StudentRegressionTestSuite
```

### Coverage Raporu ile Test Çalıştırma

```bash
mvn clean test jacoco:report
```

Coverage raporunu görüntülemek için:
```bash
# Windows
start target/site/jacoco/index.html

# Linux/Mac
open target/site/jacoco/index.html
```

## Test Coverage Hedefi

**Hedef:** En az %80 code coverage

JaCoCo plugin'i otomatik olarak coverage'ı kontrol eder ve %80'in altındaysa build'i başarısız yapar.

## Test Dosya Yapısı

```
src/test/java/com/example/studentManagment/
├── controller/
│   └── StudentControllerIntegrationTest.java
├── e2e/
│   └── StudentE2ETest.java
├── regression/
│   └── StudentRegressionTest.java
├── repository/
│   └── StudentRepositoryTest.java
├── service/
│   └── StudentServiceTest.java
├── ui/
│   └── StudentUITest.java
└── StudentRegressionTestSuite.java
```

## Test Bağımlılıkları

- **JUnit 5** - Test framework
- **Mockito** - Mocking framework
- **Spring Boot Test** - Spring test utilities
- **Selenium WebDriver** - UI/E2E testleri için
- **WebDriverManager** - Otomatik driver yönetimi
- **AssertJ** - Fluent assertions
- **JaCoCo** - Code coverage

## Notlar

1. **Headless Mode:** UI ve E2E testleri headless Chrome kullanır (CI/CD için uygun)
2. **Test Isolation:** Her test öncesi veritabanı temizlenir (`@BeforeEach`)
3. **Test Profiles:** Tüm testler `test` profile'ı kullanır (H2 database)
4. **Random Port:** E2E ve UI testleri random port kullanır (port çakışmasını önler)

## Sorun Giderme

### ChromeDriver Bulunamadı
WebDriverManager otomatik olarak indirir. Eğer sorun yaşarsanız:
```bash
mvn clean test
```

### Port Çakışması
Testler random port kullanır. Eğer hala sorun yaşarsanız:
- `application-test.properties` dosyasında `server.port=0` olduğundan emin olun

### Coverage Raporu Oluşmuyor
```bash
mvn clean test jacoco:report
```

## İletişim

Test suite'i hakkında sorularınız için lütfen proje dokümantasyonuna bakın.
