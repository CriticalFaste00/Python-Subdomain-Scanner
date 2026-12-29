# Alt-alan-ad-taray-c-Sub-Domain-Scanner-
Python ile geliştirilmiş,aktif alan adlarını (subdomain) tespit eden temel bilgi toplama aracıdır.

Python Subdomain Bulucu

Hedef bir alan adına (domain) bağlı aktif alt alan adlarını (subdomain) tespit etmek amacıyla geliştirilmiş, Python tabanlı temel seviye bir bilgi toplama (reconnaissance) aracıdır.
Harici hiçbir kütüphane kurulumu gerektirmeden, doğrudan Python'ın standart urllib modülü kullanılarak çalışır.

Özellikler

• Sıfır Bağımlılık: Ekstra paket kurulumu gerektirmez, standart Python ortamında doğrudan çalışır.
• HTTP/HTTPS Kontrolü: Tanımlı kelime listesindeki alt alan adlarına istek göndererek yanıt veren aktif adresleri listeler.
• Zaman Aşımı Yönetimi: Yanıt vermeyen veya mevcut olmayan adreslerde bekleme yapmadan taramaya devam eder.

Kurulum ve Kullanım

1. Dosyayı bilgisayarınıza indirin.
2. subdomain_bulucu.py dosyası içerisindeki hedef_site değişkenini taramak istediğiniz alan adı ile güncelleyin.
3. Terminal veya Python IDLE üzerinden dosyayı çalıştırın:
4. python subdomain_bulucu.py
BUNUN GİBİ YANİ ÖRNEK ÇIKTI:
google.com icin tarama basliyor...
Bulundu: https://www.google.com
Bulundu: https://mail.google.com
Bulundu: https://drive.google.com
Bulundu: https://maps.google.com
Bulundu: https://blog.google.com
Tarama bitti.
