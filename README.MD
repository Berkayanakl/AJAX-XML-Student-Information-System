# 🎓 AJAX Öğrenci Bilgi Sistemi

Bu proje, XML formatındaki verileri AJAX (XMLHttpRequest) kullanarak dinamik bir şekilde web sayfasına çeken basit bir bilgi sistemi uygulamasıdır.

## 🚀 Özellikler
* **Dinamik Veri Yükleme:** Sayfa yüklendiğinde `veriler.xml` dosyasındaki tüm öğrenciler tabloya aktarılır.
* **Detay Görüntüleme:** Tablodaki bir öğrenciye tıklandığında, o öğrenciye ait bölüm ve sınıf gibi detay bilgiler AJAX ile anlık olarak üst kısma getirilir.
* **Minimal Tasarım:** CSS ile yapılandırılmış temiz ve anlaşılır bir kullanıcı arayüzü.

## 🛠️ Kurulum ve Çalıştırma
1. `index.html` ve `veriler.xml` dosyalarını aynı klasöre koyun.
2. Tarayıcıların güvenlik politikaları (CORS) nedeniyle, dosyaları direkt çift tıklayarak açmak yerine bir yerel sunucu (VS Code **Live Server** vb.) üzerinden çalıştırın.

## 🏗️ Kullanılan Teknolojiler
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **Veri Formatı:** XML
* **İletişim:** AJAX (XMLHttpRequest)