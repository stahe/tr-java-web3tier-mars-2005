# Struts, Spring ve Java ile Üç Katmanlı Web Mimarileri ve MVC Mimarileri

🔗 **İlgili belge:**
[Struts, Spring ve Java ile Üç Katmanlı Mimariler ve MVC Mimarileri](https://stahe.github.io/tr-java-web3tier-mars-2005/)

---

## 📘 Giriş

Bu depo, Mart ve Temmuz 2005 tarihleri arasında Developpez.com'da yayınlanan iki makalenin içeriğini barındırmaktadır.
Bu makaleler, Java web mimarilerini pedagojik ve adım adım bir yaklaşımla ele almaktadır:

1. **Spring IoC**
   Spring çerçevesini kullanarak **Inversion of Control (IoC)**, diğer adıyla **Dependency Injection (DI)** kavramına giriş.

2. **Üç katmanlı web mimarilerinin üç örneği**
   **MVC (Model–View–Controller)** mimarisine göre uygulanan ve üç teknik varyantta detaylandırılan, çevrimiçi satın alımların yönetimi için basitleştirilmiş bir web uygulamasının sunumu.

---

## 🏗️ Ele alınan mimariler

Örnek uygulama, **üç katmanlı** bir mimariye göre yapılandırılmıştır:

* **Görünüm Katmanı (View)**
* **İş Mantığı (Business Logic)**
* **Veri Katmanı (Data Access)**

**MVC** modeli üç farklı şekilde uygulanmıştır:

### 1️⃣ Servlet + JSP

* Bir **denetleyici servlet**
* Görünümler için **JSP sayfaları**
* Manuel MVC mimarisi

### 2️⃣ Struts

* **Struts** çerçevesine dayalı MVC uygulaması
* `ActionServlet` aracılığıyla kontrolün merkezileştirilmesi
* Eylemlerin bildirimsel eşlemesi

### 3️⃣ Spring MVC

* **Spring MVC** çerçevesinin kullanımı
* Spring'in IoC konteyneri ile entegrasyon
* Bağımlılık enjeksiyonuna odaklı yapılandırma

---

## 🎯 Öğrenme Hedefleri

* **Üç katmanlı mimari** ilkesini anlamak
* **Java web ortamında MVC modelini** kavramak
* **Kontrolün Tersine Çevrilmesi (IoC)** ve bağımlılık enjeksiyonu ile tanışmak
* MVC uygulamasının farklı yaklaşımlarını karşılaştırmak
* Manuel uygulamaya kıyasla çerçevelerin avantajlarını anlamak

---

## 🧩 Kullanılan teknolojiler

* Java
* Servlet'ler
* JSP
* Struts
* Spring Framework
* Spring MVC

---

## 📚 Hedef kitle

Bu materyal şunlar için hazırlanmıştır:

* Klasik web mimarilerini anlamak isteyen Java geliştiricileri
* “Manuel” MVC ile bir çerçeve aracılığıyla uygulanan MVC’yi karşılaştırmak isteyen herkes

---

## 🏷️ Tarihsel bağlam

Bu makaleler 2005 yılına aittir ve o dönemde Java web geliştirme alanındaki durumu yansıtmaktadır.

