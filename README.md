# Bilişim Sistemleri Altyapı ve Teknolojileri — Kulüp Sunucusu

- **Ad Soyad:** Bilgehan Yetkin
- **Port:** 8029

## Adımlar

- **Adım 0 — Depo Kurulumu:** GitHub üzerinde `bsat-kulup-sunucu` adında herkese açık boş bir depo oluşturuldu ve SSH anahtarı tanımlanarak WSL Ubuntu ortamındaki `~/kulup-sunucu` dizinine klonlandı. Git kullanıcı adı ve e-posta ayarları yapılıp kanıt dosyaları için `kanitlar/` klasörü açıldı.
- **Adım 1 — Makineyi Tanıma:** `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla sistemin bellek (7.7 GiB), kök disk kullanımı (%1), 8 işlemci çekirdeği ve ağ arayüzü/IP bilgileri incelendi. Çıktılar sırasıyla `kanitlar/1-makine.txt` dosyasına kaydedildi.
- **Adım 2 — Kulüp Klasörü:** `kulup` grubu oluşturularak kullanıcı bu gruba eklendi ve web dosyaları için `/srv/kulup` dizini açıldı. Dizinin sahipliği `bilgehan:kulup`, izinleri ise `775` (`drwxrwxr-x`) olarak ayarlanıp kanıtlar `kanitlar/2-klasor.txt` dosyasına yazıldı.
- **Adım 3 — Web Sunucusu (Nginx):** Nginx kuruldu ve `/etc/nginx/sites-available/default` dosyasında dinleme portu `8029`, kök dizin ise `/srv/kulup` olarak güncellendi. Yapılandırma `nginx -t` ile doğrulandıktan sonra servis yeniden başlatılıp açılışta otomatik çalışacak şekilde etkinleştirildi; durum ve ayar kopyası `kanitlar/3-nginx.txt` ile `kanitlar/3-nginx-ayar.txt` dosyalarına kaydedildi.
- **Adım 4 — Duyuru Betiği ve Cron:** `duyurular.txt` dosyasındaki satırları okuyup tarih ve duyuru sayısıyla `/srv/kulup/index.html` üreten `duyuru.sh` betiği tamamlandı ve çalıştırma izni verildi. Betiğin her 5 dakikada bir otomatik çalışması için `crontab` kaydı tam yol ile eklendi ve kanıtlar `kanitlar/4-cron.txt` dosyasına alındı.
- **Adım 5 — Ağdan Kontrol:** `ss -tln | grep 8029` ile Nginx'in 8029 portunu dinlediği, `curl -sI http://localhost:8029` ile de `HTTP/1.1 200 OK` yanıtı döndüğü doğrulandı. Çıktılar `kanitlar/5-ag.txt` dosyasına kaydedildi.
- **Adım 6 — Günlükler:** `sudo journalctl -u nginx` ile Nginx servisinin son 5 systemd günlüğü ve `/var/log/nginx/access.log` dosyasının son 5 erişim kaydı alındı. İki çıktı sırasıyla `kanitlar/6-gunluk.txt` dosyasına yazıldı.
- **Adım 7 — Yedekleme:** `~/yedek` klasörü oluşturuldu ve `/srv/kulup` dizini `tar -czf` ile `kulup-2026-12-20.tar.gz` adında tarihli arşive yedeklendi. Arşivin boyutu (`ls -lh`) ve içeriği (`tar -tzf`) açılmadan listelenip `kanitlar/7-yedek.txt` dosyasına kaydedildi.
- **Adım 8 — README ve GitHub:** Her adım ayrı bir commit olarak GitHub'a gönderildi ve yapılan tüm adımlar ile kullanılan araçlar bu `README.md` dosyasında özetlendi.

## Yapay Zekâ Kullanımı

Bu ödevde WSL Ubuntu kurulumu, `systemd` yapılandırması, komutların düzenlenmesi, `duyuru.sh` betiğindeki satır sayma (`cat | wc -l`) ve tarih (`date`) ifadelerinin kontrolü ile çıktıları yorumlama aşamalarında yapay zekâ asistanından destek alındı. Tüm komut çıktıları incelenerek doğrulandı ve her adım ayrı commit olarak depoya eklendi.
