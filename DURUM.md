# Güncel durum · R21 sonrası, R22 öncesi

Oyun testleri sona erdi. Devir sırasında yeni oyun başlatılmadı. Canlı süreç, CKAN seçimi ve kayıt zamanı her oturumda yeniden saptanır. Eski raporlardaki PID, klasör seçimi veya yetkilendirme geçerli sayılmaz.

## Hangi dosya ne?

- KSP-Antigravity/Deney-01 = Samanyolu. Kullanıcının aktif ana oyunu ve kariyeri. Açma, yazma, silme, eşitleme. Eski Volumetric, KSP Kesif ve English yollarını kullanma.
- KSP-Antigravity/Andromeda = tek test kurulumu. CKAN başlığının sonu tam bu klasör olmalı. Yeni deneme için ayrı kayıt kopyası. Eski R19-Test adına rağmen kullanıcı burada da ilerleme kaydetti. Koru. Son testlerin kaynağı R19-Test/quicksave.sfs. Yenisi varsa kontrol et. persistent, isimli kayıt ve quicksave farklı zaman çizgileri olabilir.
- R21/Lab-after test arşivi. R21/disabled-probe.dll oyun dışında. R21/R21.dll de çalışma klasöründe kalır. Eski yardımcıları GameData içine geri taşıma. R21/Rapor.md, bench.txt, KSP.log, Kesif.html ve metrics.csv yerel kanıt.
- GitHub belgeleri güncel ortak hafıza. Yerel CODEX-DEVIR.txt, BASLA.txt, SON-DURUM.md, DEVIR.md, GERI-DONUS.md tarihsel notlardır. Özellikle ilk devirdeki Mun testi ve ana oyun seçimi güncel başlangıç değildir.

## Ölçülmüş sonuçlar

CKAN Andromeda, RTX 5070 Ti, 1920×1080. 45 parçalı Two-Stage Lander, 2 mürettebat. Ovin ve Lapat'ta iki tur yüzeye iniş. İkinci tur 500 m'den kontrollü hızla, çarpışma koruması kapalı. Her ikisinde 45 parça, LANDED, 0 m/s. Doğrudan yüzeye ışınlama yerine test yöntemi düzeltildi. Motor genelinde zemin hatası giderildi diye duyurma.

Kamera işareti düzeltildi. +90° komutuyla yüzey dikeyinden yaklaşık 1,1–1,3° sapma. Uçuş serisinde irtifa aracın yerden yüksekliği, kamera 38 m üstte. Kamera serisinde araç yerde. Test aracı değişiklikleri normal oyunda etkin değil.

Tek kalıcı R21 yaması GameData/zzz_R21_Dorau.cfg. Dorau halkası tiles 1 → 0, thickness 0.2 → 0. Orijinal doku ve yarıçaplar korunuyor. Bis'te Scatterer istisnası tekrarlanmadı, Dorau halkası görüntülendi. Yandan kalınlık kaybı mümkün. Geri almak için oyun kapalıyken yalnız bu yama dosyasını hash doğrulamasından sonra oyun dışına taşı.

Toplam ekran kartı belleği hedefi 13–15 GiB. R21 hedef dünyaları 13,43–14,25 GiB. Rampada 15,16 GiB ile hedef aşıldı. Dorau tek temizlikte 480 MiB azalma. Kalıcı sınır ve uzun test yok. Ovin 89–121, Lapat 83–109, Bis 87–110 FPS kısa çekim örnekleri. Bis geçişinde 5,3 FPS ve 1598 ms kare süresi görüldü. Grafik ayarı düşürülmedi.

R21 sonunda R19-Test içindeki DistantObject ayarı yedekten tamamlandı. 15/15 dosyanın SHA256 değerleri ilk ölçümle aynı. Tekrarlanan ayar kaybı ilk öncelik. R22 henüz başlamadı.

## GitHub Releases aktarımı · tamamlandı
r21-andromeda-20261227 aktarımı 27 Aralık 2026 14.02.58'de COMPLETE verdi. GitHub API doğrulaması 27 Aralık 14.42: sürüm taslak değil, yayımlanmış, 17 varlığın tamamı uploaded. 14 KSP-0xx.bin parçası, OKU.txt, GeriYukle.py ve SHA256SUMS.txt uzakta; ANAHTAR.txt yalnız yerelde kaldı. İkinci yükleme, pack.py, scan.py, Git LFS veya anahtar değişikliği yapılmadı. Öncelik değişikliği kapandı, sıra normal K01'de.

## K01 · oyun öncesi inceleme (27 Aralık 14.5x)
Andromeda CKAN kaydı DistantObject 2.2.1.8 kurulu diyor. Resmi GitHub sürüm kutusu indirildi, SHA256 değeri CKAN indirme özetiyle aynı (eb32c6ea...). Kutudaki ve yerel DistantObject.dll aynı: f7e91744... Ancak DLL sürüm metni 2.2.1.7 /L. Yukarı akış 2.2.1.8 düzeltmesi 772506589f, Settings.cs içine OnFlightReady ekleyip #65 "Revert to Launch ayarı varsayılana döndürüyor" hatasını kapatıyor; paketteki DLL bu metodu içermiyor. Paket changelog 2.2.1.8 dese de ikili düzeltmesiz görünüyor. R20 ve R21 loglarında R20-Lab/R21-Lab kullanılmış, R19-Test hiç geçmiyor. R19-Test/AddOns/DistantObject klasörü 27 Aralık 12.23.31'de yedekten yeniden kurulmuş; hash 19061cfe... yedekle aynı. Sıradaki adım: R22-Lab kopyasında oyun açılışı, menü, kayıt açılışı, sahne değişimi ve kapanışta Settings.cfg varlığını ölçmek.
