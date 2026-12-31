# Güncel durum · R22 K01 sonrası

Oyun testleri sona erdi. Devir sırasında yeni oyun başlatılmadı. Canlı süreç, CKAN seçimi ve kayıt zamanı her oturumda yeniden saptanır. Eski raporlardaki PID, klasör seçimi veya yetkilendirme geçerli sayılmaz.

## Hangi dosya ne?

- KSP-Antigravity/Deney-01 = Samanyolu. Kullanıcının aktif ana oyunu ve kariyeri. Açma, yazma, silme, eşitleme. Eski Volumetric, KSP Kesif ve English yollarını kullanma.
- KSP-Antigravity/Andromeda = tek test kurulumu. CKAN başlığının sonu tam bu klasör olmalı. Yeni deneme için ayrı kayıt kopyası. Eski R19-Test adına rağmen kullanıcı burada da ilerleme kaydetti. Koru. Son testlerin kaynağı R19-Test/quicksave.sfs. Yenisi varsa kontrol et. persistent, isimli kayıt ve quicksave farklı zaman çizgileri olabilir.
- R21/Lab-after test arşivi. R21/disabled-probe.dll oyun dışında. R21/R21.dll de çalışma klasöründe kalır. Eski yardımcıları GameData içine geri taşıma. R21/Rapor.md, bench.txt, KSP.log, Kesif.html ve metrics.csv yerel kanıt.
- R22/Lab-after son doğrulama laboratuvarı, R22/Lab-repro ilk yeniden üretim kopyası, R22/Kayit R19-Test yedeği, R22/R22Probe.dll arşiv test eklentisi. R22Probe Andromeda/GameData içinden çıkarıldı, R22-Lab saves dışında arşivde. R22/Rapor.md, bench.txt, watcher.txt, stages.txt, title-fix.txt, cleanup.txt ve hash TSV'leri yerel kanıt.
- GitHub belgeleri güncel ortak hafıza. Yerel CODEX-DEVIR.txt, BASLA.txt, SON-DURUM.md, DEVIR.md, GERI-DONUS.md tarihsel notlardır. Özellikle ilk devirdeki Mun testi ve ana oyun seçimi güncel başlangıç değildir.

## Ölçülmüş sonuçlar

CKAN Andromeda, RTX 5070 Ti, 1920×1080. 45 parçalı Two-Stage Lander, 2 mürettebat. Ovin ve Lapat'ta iki tur yüzeye iniş. İkinci tur 500 m'den kontrollü hızla, çarpışma koruması kapalı. Her ikisinde 45 parça, LANDED, 0 m/s. Doğrudan yüzeye ışınlama yerine test yöntemi düzeltildi. Motor genelinde zemin hatası giderildi diye duyurma.

Kamera işareti düzeltildi. +90° komutuyla yüzey dikeyinden yaklaşık 1,1–1,3° sapma. Uçuş serisinde irtifa aracın yerden yüksekliği, kamera 38 m üstte. Kamera serisinde araç yerde. Test aracı değişiklikleri normal oyunda etkin değil.

Tek kalıcı R21 yaması GameData/zzz_R21_Dorau.cfg. Dorau halkası tiles 1 → 0, thickness 0.2 → 0. Orijinal doku ve yarıçaplar korunuyor. Bis'te Scatterer istisnası tekrarlanmadı, Dorau halkası görüntülendi. Yandan kalınlık kaybı mümkün. Geri almak için oyun kapalıyken yalnız bu yama dosyasını hash doğrulamasından sonra oyun dışına taşı.

Toplam ekran kartı belleği hedefi 13–15 GiB. R21 hedef dünyaları 13,43–14,25 GiB. Rampada 15,16 GiB ile hedef aşıldı. Dorau tek temizlikte 480 MiB azalma. Kalıcı sınır ve uzun test yok. Ovin 89–121, Lapat 83–109, Bis 87–110 FPS kısa çekim örnekleri. Bis geçişinde 5,3 FPS ve 1598 ms kare süresi görüldü. Grafik ayarı düşürülmedi.

R21 sonunda R19-Test içindeki DistantObject ayarı yedekten tamamlandı. 15/15 dosyanın SHA256 değerleri ilk ölçümle aynı. Tekrarlanan ayar kaybı K01 olarak 27 Aralık 15.1x'te kapatıldı.

## GitHub Releases aktarımı · tamamlandı
r21-andromeda-20261227 aktarımı 27 Aralık 2026 14.02.58'de COMPLETE verdi. GitHub API doğrulaması 27 Aralık 14.42: sürüm taslak değil, yayımlanmış, 17 varlığın tamamı uploaded. 14 KSP-0xx.bin parçası, OKU.txt, GeriYukle.py ve SHA256SUMS.txt uzakta; ANAHTAR.txt yalnız yerelde kaldı. İkinci yükleme, pack.py, scan.py, Git LFS veya anahtar değişikliği yapılmadı. Öncelik değişikliği kapandı, sıra normal K01'de.

## K01 · oyun öncesi inceleme (27 Aralık 14.5x)
Andromeda CKAN kaydı DistantObject 2.2.1.8 kurulu diyor. Resmi GitHub sürüm kutusu indirildi, SHA256 değeri CKAN indirme özetiyle aynı (eb32c6ea...). Kutudaki ve yerel DistantObject.dll aynı: f7e91744... Ancak DLL sürüm metni 2.2.1.7 /L. Yukarı akış 2.2.1.8 düzeltmesi 772506589f, Settings.cs içine OnFlightReady ekleyip #65 "Revert to Launch ayarı varsayılana döndürüyor" hatasını kapatıyor; paketteki DLL bu metodu içermiyor. Paket changelog 2.2.1.8 dese de ikili düzeltmesiz görünüyor. R20 ve R21 loglarında R20-Lab/R21-Lab kullanılmış, R19-Test hiç geçmiyor. R19-Test/AddOns/DistantObject klasörü 27 Aralık 12.23.31'de yedekten yeniden kurulmuş; hash 19061cfe... yedekle aynı. Bu incelemenin ardından R22-Lab ile canlı yeniden üretim yapıldı; sonuç aşağıda.

## K01 · tamamlandı (27 Aralık 15.1x)
Kök neden KSPe.Light.DOE 2.5.5.3 içindeki HierarchySave<T>.Migrate ve Directory.Migrate. KSPe eski AddOns yolunu HighLogic.CurrentGame.Title değerinden türetiyor; hedef ise gerçek kayıt klasörü. R20/R21/R22 lab kopyalarında klasör adı değişmiş ama içerideki Title R19-Test (CAREER) kalmıştı. Bu yüzden ilk kayıt-İO çağrısında KSPe saves/R19-Test/AddOns/DistantObject klasörünü hedef laboratuvara kopyaladı, sonra kaynak klasörü ve Settings.cfg dosyasını sildi. R22 ilk oturumda 15:03:17.398'de watcher silmeyi yakaladı; lab hash'i 19061cfe... aynı kaldı. R19-Test yedekten geri kondu, 15/15 dosya R22/Kayit ile aynı. Laboratuvar kopyasının 8 sfs dosyasındaki üst düzey Title R22-Lab (CAREER) yapıldı. İki temiz kapanışta (oturum 2 ve 3) R19-Test kaynağı ve 8 sfs dosyası hash farkı sıfır; srcHash ve labHash 19061cfe... tüm aşamalarda aynı. Mod kaldırılmadı, Andromeda GameData'da kalıcı değişiklik yok, R22Probe çıkarıldı, R22-Lab R22/Lab-after altına arşivlendi. Gelecekte kopya kayıt açılacaksa kopyanın tüm sfs dosyalarındaki Title klasör adıyla eşitlenmeli; aksi halde KSPe kaynak kaydın AddOns/<mod> klasörünü taşıyıp siler. Ayrıntı R22/Rapor.md ve veri/R22.csv. Ayrı upstream bulgusu: DistantObject 2.2.1.8 paketinin DLL'i 2.2.1.7 /L ve 772506589f OnFlightReady düzeltmesi yok; bu K01 silme nedeni değil.

## R23 · 30 Aralık 2026 · Codex · yalnız dosya çalışması

Öncelik R23 doğrulaması. KSP ve CKAN açılmadı. R21 GitHub sürümü yayımlanmış, 14 şifreli parça ve 3 yardımcı dosya var. SHA256SUMS içindeki 16 özet GitHub varlıklarıyla eşleşti. Bu yedek R22 ve R23'ü içermez. Tekrar yükleme başlatma. K01 çözümünü koru, laboratuvarın her sfs dosyasında Title kopya klasörüne ait olmalı.

- Andromeda'nın 27 Aralık son günlüğü R23/before.log olarak saklandı. 16.33.57–16.38.08 aralığında FreeIva.InternalModuleFreeIva.Update 35.763 NullReferenceException, VertexHeightOblateAdvanced iki kamera yönteminde 3+3 hata. İlk sayı 251 ayrı saniye diliminde. Kaynak kodu eksik parça ya da iç model olasılığına işaret ediyor. Hangi nesnenin eksik olduğu kesinleşmedi.
- GameData/R23Guard.dll, yalnız Andromeda yolu ve incelenen iki mod derlemesiyle çalışan Harmony koruması. Geçersiz kabin nesnelerinde o güncellemeyi atlar. Kamera durumu eksikse özel ön işlem yerine stok yönteme izin verir. Orijinallere yazılmadı. Yerel R23/R23Guard.cs, build.ps1, Test.cs, check.py. Oyun kütüphaneleriyle derlendi. Sahte nesnelerle 24 koşul geçti. Harmony bağlanması ve oyun içi davranış henüz denenmedi.
- GameData/zzz_R23_Masks.cfg Gurdamma hava ve bulut maskelerinde eşit SHA256 ve AlphaMap kırmızı kanal tanımını kullanan iki yolu ortaklaştırmayı hedefler. Hiçbir doku silinmedi. R23/audit.py taramasında 1 MiB üzeri 69 aynı içerik grubu ve 454 MiB disk tekrarı var. Bu VRAM kazancı değildir. Bir kısmı zaten R18 dışlama listesinde. KSPCommunityFixes bellek, PQS, ışın ve harita iyileştirmeleri zaten açık.
- Bir sonraki izinli CKAN testinde R23/check.py ile üç ready satırı, sürüm atlaması ve iki istisna grubunu denetle. Aynı sahneleri yeniden üretmeden sıfır hatayı başarı sayma. Kabin, IVA/EVA, döner modül, Kerbin uçuşundan takip merkezine geçiş, eğik gezegen kamera modları ve Gurdamma bulutları kontrol edilecek. Önbellek referans hedefi CloudsHighCoverage 4, WeatherHighCoverage 0. K02 ve K03 açık. FPS, VRAM ve beyaz iz henüz doğrulanmadı.
- Geri alma için oyun kapalıyken yalnız R23Guard.dll ve zzz_R23_Masks.cfg özetlerini veri/yerel-yamalar.tsv ile karşılaştır. Eşleşiyorsa GameData dışındaki boş bir arşive taşı. Modlar güncellenirse korumayı ve maske eşitliğini yeniden değerlendir. Samanyolu'na aktarma yok.

## R24 · 31 Aralık 2026 · Codex · çevrimdışı bellek düzenlemesi

KSP ve CKAN başlatılmadı. Samanyolu'na yazılmadı. R23 halen oyun içinde doğrulanmadı. Son mevcut günlük 27 Aralık, önceki ölçüm. R19Care temizlik aralıkları 1,844 / 1,761 / 2,008 / 2,171 / 2,306 saniye. Toplam 10,09 saniye duvar saati. Bunlar kare donması veya kazanılmış süre değildir.

Andromeda GameData/AndromedaCare.dll güncellendi. R19 yüzey koruması aynı. R24 yalnız Andromeda yolunda çalışır. Aktif uçuşta temizlik başlatmaz. Uzay merkezinde veya duraklatılmış uçuşta sahne değişiminden sonra 12 saniye bekler. Asgari aralık 90 saniye. Unity ayrılmış bellek ölçümü varsa ve artış 512 MiB altında ise geçişten sonraki temizlik için son işlemden itibaren 180 saniye bekler. Aynı dünyada yeni duraklatmada 600 saniye ve en az 512 MiB büyüme ile tekrar mümkündür. Koşulsuz GC.Collect kaldırıldı. Unity bellek sayacı VRAM değildir. [R24Care] done satırları süre, Unity tahsisi, yönetilen bellek farkı ve GC döngülerini raporlar.

GameData/zzz_R24_Optional.cfg yalnız eski UniversalStorage modeli olmayan KspiGasifier derleme girişimini koşullu olarak dışlar. Model kurtarılmadı. Son önbellekte 1 eşleşme, Andromeda araç ve kayıtlarında kimlik eşleşmesi yok. Çalışan parçaları ve görsel ayarları değiştirmedik. ModuleManager sonucu oyun açılınca kontrol edilecek.

Yerel R24 içinde AndromedaCare.cs, Policy.cs ve Test.cs. KSP kütüphaneleriyle derlendi. 19 koşul kontrolü ve 1000 aktif uçuş döngüsü simülasyonu geçti. R24/check.py günlüğü inceler. R24/measure.ps1 yalnız açık Andromeda sürecinde elle başlatılır, 30 dakika boyunca 10 saniye aralıklı bellek verisi için hazırlandı. Sadece sözdizimi kontrol edildi. R23/check.py ile kabin ve kamera hatalarını ayrıca denetle.

Sonraki izinli testte KSC, Mun, Kerbin ve IVA/EVA turunu aynı ayarlarla karşılaştır. Aktif uçuşta temizlik, duraklatmada gecikme, RAM büyümesi, KspiGasifier derleme ve ModuleManager hata satırlarını kontrol et. FPS ve bellek kazanımı ölçülmedi. Geri alma için oyunu kapat, veri/yerel-yamalar.tsv özetlerini doğrula, yeni iki dosyayı arşive al ve R24/R19-original.dll dosyasını Andromeda/GameData/AndromedaCare.dll adıyla geri koy. Eski SHA256 6C347D5668576CC22980FF0AB8867D62EC2826E71B10F3B24968716313A78D9A.
