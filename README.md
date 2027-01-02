# Melisa & Ufuk — TR / EN + güvenlik güncellemesi

Mevcut kişisel davetiyenin renk rotasyonu, masal kitabı, 16 Ekim 2027 tarihi ve Gazi Orduevi bilgileri korunur. Sağ üst TR/EN düğmeleri kapak, davetiye, katılım alanları ve bağımsız Worker yönetim panelinde bulunur. Diller arasında geçiş mevcut temayı yeniden seçmez.

## GitHub + Cloudflare (tarayıcıdan)

1. Önce mevcut GitHub dosyalarını ve D1 veritabanını yedekleyin. Mevcut D1 veritabanını silmeyin.
2. Cloudflare Dashboard > Workers & Pages > D1 > mevcut davetiye veritabanı > Console. `PRAGMA table_info(rsvps);` ile `guest_contact` sütununu kontrol edin. Eğer eksikse ve `rsvps` tablosu varsa **yalnızca bir kez** `ALTER TABLE rsvps ADD COLUMN guest_contact TEXT;` çalıştırın. Tablo yoksa doğrudan schema.sql ile yeni tabloyu oluşturun. Sonra schema.sql dosyasındaki komutların tamamını çalıştırın. SQL mevcut RSVP satırlarını silmez; oturum ve rate-limit tablolarını IF NOT EXISTS ile oluşturur.
3. Workers & Pages > davetiyeapp-api > Settings > Bindings: mevcut D1 veritabanınızın değişken adı DB olmalı. Variables and Secrets: SITE_URL tam GitHub Pages adresi (https://.../davetiyeapp/), ADMIN_USERNAME, ADMIN_PASSWORD (en az 16 karakter), RATE_LIMIT_SECRET (en az 32 karakter). Parolalar ve RATE_LIMIT_SECRET Cloudflare Secret olmalı. Önceki değerleri güvenli şekilde saklayın; depoya yüklemeyin.
4. Worker > Edit code: cloudflare-worker.txt içeriğinin tamamını yapıştırıp Deploy. /health endpoint'ini (GET) kontrol edin; {"ok":true} dönmeli.
5. GitHub davetiyeapp deposu: index.html, config.js, _headers dosyalarını mevcut web sayfasının konumuna yükleyin. config.js bu pakette sizin mevcut workers.dev adresinizle hazırlanmıştır. GitHub Pages _headers dosyasını uygulamaz; HTML içindeki CSP meta bu nedenle ayrıca bulunmaktadır. Cloudflare Pages kullanırsanız _headers devreye girer.
6. Canlı davet sayfasında TR/EN, kitap açılışı, kişi sayısı (1–10), örnek test RSVP ve Cloudflare Worker /admin ekranını doğrudan yeni sekmede açarak kontrol edin. Test RSVP'yi gerçek davetlilere karıştırmayın; kendi D1 panelinizden yalnızca o test satırını kaldırabilirsiniz.

## v3 — Aile bilgileri
- Worker yönetici panelinde Melisa ve Ufuk için ayrı anne/baba alanları eklendi. Dördü de opsiyonel. Doldurulan isimler davetiyede isimlerin altında gösterilir; boşken alan görünmez.
- **Güncelleme için** önce D1 Console'da schema.sql içindeki yeni wedding_family_settings tablosunu oluşturun, sonra cloudflare-worker.txt ve GitHub'daki index.html dosyasını güncelleyin. Var olan RSVP tablosunu silmeyin. config.js ve önceki secret değerleri değişmez.
- Aile bilgileri davetlilere gösterileceği için herkese açık içeriktir. Yönetici yazma erişimi mevcut güvenli oturum ve Origin kontrollerini kullanır. Aile isimlerini özel tutmak istiyorsanız ilgili alanları boş bırakın.

## Güvenlik kapsamı
- İzinli Origin ve JSON türü, sınırlı istek boyutu (12 KB), katı UUID ve alan şeması, ad-soyad ve iletişim doğrulama, sahte form alanı kontrolü.
- Prepared statement, tahmin edilemez oturum token'ı (D1'de yalnızca hash), Secure HttpOnly SameSite=Strict cookie, 8 saat oturum, oturum iptali, limitli parola denemesi.
- Origin/Fetch Metadata kontrolü (admin login/logout), IP temelli hash'li D1 rate limit (RSVP 30 / 10 dk, giriş 8 / 15 dk). Bu önlemler botları tamamen engellemez; canlıda Turnstile/WAF ve izleme önerilir.
- CSP: statik davetiyede hash tabanlı, yönetim panelinde nonce tabanlı script politikası. Güvenli CSV çıktısı, yetkisiz admin erişiminin reddi, genel hata cevabı.
- Bu kişisel davetiye ziyaretçilere dosya yükleme veya sunucuda URL getirme fonksiyonu sunmaz. Dolayısıyla webshell/reverse shell, PHP çalıştırma ya da uzak URL alma için yeni bir yüzey eklenmedi. Ticari ürünün yükleme katmanı ayrı pakettedir.
- Güvenlik %100 garanti değildir. Üretime aldıktan sonra gerçek Cloudflare ortamında yetki, origin, D1, header ve rate-limit testlerini yeniden çalıştırın. GitHub Pages kaynak HTML herkese açık olabilir; admin verisi ve sırlar asla depoya konulmamalıdır.

## Test
Node 22.13+ sürümünde `node test-worker.mjs` ile geçici SQLite üzerinde çalışır; canlı D1'e yazmaz.

## v3.1
Aile adlarının üzerinde Melisa'nın ailesi / Ufuk'un ailesi başlıkları gösterilir. v3 kuruluysa yalnızca index.html dosyasını güncellemeniz yeterlidir; veritabanı ve Worker değişmez.

## v3.2 — İsteğe bağlı geri sayım
Mevcut kurulumda şu sırayla güncelleyin:
1. Cloudflare D1 > davetiyeapp-db > Console: yalnızca countdown-migration.sql içeriğini çalıştırın. Mevcut RSVP ve aile bilgileri korunur.
2. Worker davetiyeapp-api > Edit code: cloudflare-worker.txt içeriğini yapıştırıp Deploy edin. Secret ve DB binding ayarlarına dokunmayın.
3. GitHub davetiyeapp: index.html dosyasını değiştirin.
4. Yönetici panelinde Geri sayım sayacı > Göster seçeneğini işaretleyin, isteğe bağlı saat girip kaydedin.
Düğün tarihi 16.10.2027, Türkiye saati UTC+3. Saat boşsa 00:00; sayaç varsayılan kapalı, bittiğinde sıfır ve tamamlanma mesajı. TR/EN, mevcut paletler ve CSP korunur.
