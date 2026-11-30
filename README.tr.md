# 📚 Kitap Referansları Takip Otomasyonu: kitaplarınızı, yazarlarını ve kapaklarını tek bir masaüstü uygulamasında tutun

<p>
  <img src="https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaFX-1F6FEB?logo=java&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

**JavaFX** (FXML arayüz) ve **MySQL** altyapısıyla yapılmış bir masaüstü **kitap referansı takip**
uygulaması. Kullanıcılar kayıt olabilir, giriş yapabilir ve her biri ad, yazar ve kapak resmine sahip
kitaplardan oluşan bir kataloğu yönetebilir.

[English](README.md) · **Türkçe**

## Bu nedir?

Okuduğunuz ya da kaynak göstermek istediğiniz kitapları takip etmek kısa sürede karışır. Bu masaüstü uygulaması her kullanıcıya kendi hesabını verir ve her kitabın adı, yazarı ve kapak resmiyle yer aldığı düzenli bir katalog sunar; hepsi bir MySQL veritabanında güvenle saklanır. Ekranları FXML ile kurulmuş ve verisini JDBC üzerinden kaydeden bir JavaFX uygulamasının açık ve derli toplu bir örneğidir.

- **Kişisel hesaplar:** bir kez kayıt olun, kataloğa ihtiyaç duyduğunuzda giriş yapın.
- **Görsel katalog:** kitaplar yalnızca yazı olarak değil, kapaklarıyla gösterilir.
- **Gerçek veritabanı:** MySQL her şeyi oturumlar arasında saklar.

![Okuma listeniz bir masaüstü uygulamasında](docs/images/how_it_works_tr.svg)

---

## ✨ Özellikler

- 👤 **Kullanıcı hesapları**: kayıt olma ve giriş yapma
- 📖 **Kitap kataloğu**: kitapları ad (`ad`), yazar (`yazar`) ve kapak resmi (`kapakresmi`) ile saklama
- 🖥️ **JavaFX arayüz**: FXML tabanlı birden çok sayfa
- 🗄️ JDBC ile **MySQL kalıcılığı**

---

## 🏗️ Mimari

<details>
<summary>Ayrıntılı mimari</summary>

```mermaid
flowchart TD
    subgraph View["Sunum (JavaFX / FXML)"]
        Auth["SignUp · LoggedIn"]
        Cat["Kitap katalog sayfaları"]
    end

    Ctrl["Controller'lar (Java)"]
    Methods["Methods (JDBC)"]

    Auth --> Ctrl
    Cat --> Ctrl
    Ctrl --> Methods
    Methods --> MySQL[("MySQL<br/>UserAccounts · books")]
```

</details>

---

## 📁 Proje Yapısı

```text
src/main/
├── java/com/example/otomasyon2/
│   ├── main.java        # JavaFX uygulama giriş noktası
│   ├── SignUp.java      # Kayıt ekranı controller'ı
│   ├── LoggedIn.java    # Giriş ekranı controller'ı
│   ├── page2.java /page3.java   # Katalog sayfaları
│   ├── Kitap.java       # Kitap modeli (ad, yazar, kapak)
│   └── Methods.java     # Veritabanı bağlantısı ve yardımcılar
└── resources/com/example/otomasyon2/
    ├── SignUp.fxml
    ├── LoggedIn.fxml
    ├── hello-view2.fxml
    └── hello-view3.fxml
```

---

## 🗄️ Veritabanı Kurulumu

Uygulama, `UserAccounts` tablosu (kullanıcı adı/şifre) ve bir kitap tablosu olan bir MySQL veritabanı
bekler. Kimlik bilgilerinizi yerel MySQL kurulumunuza göre `Methods.java` içinde
(`databaseName`, `databaseUser`, `databasePassword`) güncelleyin.

---

## 🚀 Çalıştırma

Bu bir **JavaFX** projesidir. Projeyi **JavaFX SDK** ile yapılandırılmış bir IDE'de (ör. IntelliJ IDEA)
açın, MySQL JDBC bağlayıcısını classpath'e ekleyin ve `main.java` dosyasını çalıştırın.

**JDK 17+** ve JavaFX çalışma ortamı gerekir.

---

## 🛠️ Teknolojiler

- **Java** + **JavaFX** (FXML arayüz)
- JDBC ile **MySQL**

---

## 📄 Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.
