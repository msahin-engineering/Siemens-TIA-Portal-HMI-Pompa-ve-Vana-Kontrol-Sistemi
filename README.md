
# Siemens TIA Portal ile HMI Pompa ve Vana Kontrol Sistemi

## 📌 Proje Hakkında

Bu proje, Siemens TIA Portal V18 ve WinCC kullanılarak geliştirilmiş, PLC tabanlı iki pompa ve iki vana kontrol uygulamasıdır.

Proje kapsamında HMI üzerinden vanaların kontrol edilmesi, pompaların başlatılıp durdurulması, zamanlayıcılarla gecikmeli çalışma ve sistem durumlarının grafiksel olarak izlenmesi gerçekleştirilmiştir.

Uygulama, PLC programlama ve HMI operatör arayüzü tasarımı konularında uygulamalı deneyim kazanmak amacıyla hazırlanmıştır.

## 🛠️ Kullanılan Teknolojiler

- Siemens TIA Portal V18
- Siemens S7-1200 PLC (CPU 1214C DC/DC/DC)
- SIMATIC WinCC
- SIMATIC HMI Runtime Simulator
- Ladder Diagram (LAD)
- PLC ve HMI Tag yapıları
- TON zamanlayıcılar
- Mühürleme devreleri
- HMI fonksiyon tuşları
- Dinamik grafik ve renk değişimi

## ⚙️ Sistem Çalışma Prensibi

### 1. Vana Kontrolü

Sistemde iki ayrı vana bulunmaktadır.

- Vana 1 ve Vana 2, HMI üzerindeki fonksiyon tuşlarıyla kontrol edilmektedir.
- PLC programında vana komutları ilgili çıkışlara aktarılmaktadır.
- Vanaların durumları HMI ekranında grafiksel olarak gösterilmektedir.

### 2. Pompa 1 Kontrolü

- Pompa 1, HMI üzerindeki P1 START komutuyla başlatılmaktadır.
- PLC programında mühürleme mantığı kullanılmaktadır.
- TON zamanlayıcıyla gecikmeli çıkış kontrolü uygulanmaktadır.
- P1 STOP komutuyla pompa durdurulmaktadır.
- Pompa çalışırken yeşil, dururken kırmızı renkte gösterilmektedir.

### 3. Pompa 2 Kontrolü

- Pompa 2, HMI üzerindeki P2 START komutuyla başlatılmaktadır.
- PLC programında Pompa 1 çalışma çıkışına bağlı izin koşulu bulunmaktadır.
- Mühürleme devresiyle çalışma komutu korunmaktadır.
- TON zamanlayıcı kullanılarak gecikmeli çalışma uygulanmaktadır.
- P2 STOP komutuyla pompa durdurulmaktadır.

### 4. HMI Görselleştirme

HMI üzerinde iki ayrı kontrol ekranı oluşturulmuştur.

**Vana Kontrol Ekranı**
- İki vana ve iki pompanın bağlantı şeması
- Vana durumlarının görsel olarak gösterilmesi
- Fonksiyon tuşlarıyla vana kontrolü

**Pompa Kontrol Ekranı**
- Pompa 1 ve Pompa 2 çalışma durumları
- Yeşil: Çalışıyor
- Kırmızı: Duruyor
- START ve STOP fonksiyon tuşları
- Ekranlar arasında geçiş

## 🖼️ Proje Görselleri

### 1. HMI Vana Kontrol Ekranı ve PLC Programı

![Vana Kontrol Ekranı](1%20-%20HMI%20Vana%20Kontrol%20Ekranı%20ve%20PLC%20Programı.png)

### 2. Pompa 1 Çalışıyor – Pompa 2 Duruyor

![Pompa 1 Çalışıyor](2%20-%20HMI%20Pompa%20Kontrolü%20–%20Pompa%201%20Çalışıyor.png)

### 3. İki Pompa Birlikte Çalışıyor

![İki Pompa Çalışıyor](3%20-%20HMI%20Pompa%20Kontrolü%20–%20İki%20Pompa%20Çalışıyor.png)

### 4. Pompa 1 Çalışıyor – Pompa 2 Duruyor

![Pompa Durumları](4%20-%20HMI%20Pompa%20Kontrolü%20–%20Pompa%201%20Çalışıyor%20Pompa%202%20Duruyor.png)

## 📂 Proje Dosyası

**Siemens-TIA-Portal-HMI-Pompa-ve-Vana-Kontrol-Sistemi (FONKSIYON TUSLARI).zap18**

Bu dosya Siemens TIA Portal V18 proje arşividir.

Projeyi incelemek için:

1. Siemens TIA Portal V18 programını açın.
2. Project > Retrieve seçeneğine girin.
3. .zap18 uzantılı proje arşivini seçin.
4. Projeyi geri yükleyin.
5. PLC programını ve HMI ekranlarını inceleyin.

## 🎯 Proje Kazanımları

Bu çalışma kapsamında aşağıdaki konularda uygulama yapılmıştır:

- PLC ile pompa ve vana kontrolü
- Ladder Diagram programlama
- START/STOP ve mühürleme devreleri
- TON zamanlayıcı kullanımı
- PLC-HMI haberleşmesi
- HMI fonksiyon tuşlarına görev atama
- Dinamik renk değişimiyle ekipman durum gösterimi
- HMI ekranları arasında geçiş
- PLC ve HMI simülasyonu

## 👨‍💻 Hazırlayan

**Mustafa Şahin**

Elektrik-Elektronik Mühendisi

GitHub: https://github.com/msahin-engineering

---

*Bu proje, endüstriyel otomasyon, PLC programlama ve HMI tasarımı alanlarında eğitim ve uygulama amacıyla geliştirilmiştir.*
