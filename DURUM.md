# Güncel durum · R32 dosya kontrolü tamam, oyun testi bekliyor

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

## R25 · 31 Aralık 2026 · Antigravity Helium · çevrimdışı düzeltme ve tekilleştirme

KSP, CKAN ve hiçbir oyun açılmadı (Valorant açık olduğu için ekran ve süreçlere dokunulmadı). Samanyolu korunuyor. Andromeda `saves/` dosyalarına dokunulmadı. R23, R24 ve R25 değişiklikleri henüz canlı oyunda doğrulanmadı.

- `GameData/R23Guard.dll` güncellendi (6.144 → 6.656 B, SHA-256 `c18b4c6b...`). Statik IL incelemesi 35.763 `FreeIva.InternalModuleFreeIva.Update` NRE'sinin (16:33:57–16:38:08, Mun→Kerbin SOI paketlenmesi) `InternalSpace.WorldToInternal` / `InternalToWorld` içinde `InternalSpace.Instance` ve `FlightGlobals.ActiveVessel` alanlarını doğrudan çözmesinden kaynaklandığını gösterdi. `R23Guard.Cabin` içine `space && space.transform && vessel && vessel.transform` kontrolü eklendi. `TestR23Guard`: 48/48 sahte test geçti.
- `GameData/AndromedaCare.dll` güncellendi (8.192 → 9.216 B, SHA-256 `cfdc5e74...`). Üç gerçek kusur düzeltildi: yield ortası sahne değişiminin `floor` değerini zehirlemesi (`Complete(after, afterId)`), tek turluk boş konum titreşiminin `pending` kurması (`emptyTicks >= 2` veya `inScene == false`), ölçümsüz (`allocated<=0`) durumda 90 s yerine 180 s bekleme. Monoton `Stopwatch` (`double`) saati ve `R25/measure.ps1` (`-NoTypeInformation`, dinamik GPU dizini; yalnız sözdizimi denetlendi) hazır. `TestR24Policy`: 1.042 kontrol geçti (1.000 aktif uçuş turunda 0 temizlik).
- Kayıpsız birebir SHA-256 doku tekilleştirme: `GameData/zz_R25_Dedup.restockblacklist` (SHA-256 `f350dcb9...`) ve `GameData/zzz_R25_Dedup.cfg` (SHA-256 `62e451fc...`). 12 dosya, **40.148.485 B (38,29 MiB)**: 9 referanssız `.dds` (12,00 MiB), 2 referanssız `.tga` (`IFS/Spaces/AKWW16`, 4,95 MiB) ve `NFLV`↔`ReStock` normal haritası (`restock-fueltank-5-1-n.dds`, 21,33 MiB, 5 `PART` yönlendirmesi). Difüz `restock-fueltank-5-1.dds` farklı olduğu için dokunulmadı. Hiçbir orijinal doku silinmedi. Canlı VRAM/RAM kazancı henüz ölçülmedi.
- Düzeltilen denetim: tüm `.restockblacklist` önekleri sonrası tekrar havuzu 160,89 MiB (R23'ün 198,22 MiB rakamı `ReStock` klasör öneklerini içermiyordu); Gurdamma maske çifti hariç 128,89 MiB; `KSP.log`'da gerçek yüklenen 5.453 dokuyla kesişim 123,55 MiB (55 grup). R25 sonrası teorik kalan havuz 85,26 MiB (`Squad/Spaces/*` 32,00 MiB pasif aday). `KSPTextureLoader` 10x/6x/5x yeniden yüklemesi `BundleUnloadDelay = 30` kaynaklı beklenen davranıştır; sızıntı değildir.
- Pasif adaylar (uygulanmadı): `PromisedWorlds` `CloudsV4`/`CloudsRedux` (19 `OBJECT`, V5 ile birlikte yükleniyor), `Scatterer` halka istisnalarının ikisi de `Jool` (`SPVE/Rings/Jool.cfg`, `tiles=50`, `thickness=1` — Dorau değil), `Tekto.cfg:451` `DEBUG_SetEveryFrame = true` (`TektoOcean` Scatterer tarafından kapalı), `VolumetricSmoke.cfg` `vapor = true` (beyaz iz **hipotezi**), `ScienceAlert` 3x `ActiveProfile` NRE, `RVA` `scale 1.00` (31 kez), `RealWindows` iç ölçek, `InterstellarTechnologies`/`RealScaleBoosters` isteğe bağlı eksik modüller.
- Ayrıntı yerel `R25/Rapor.md`, `R25/check.py` ve paylaşılan `veri/R25.tsv` içinde. Geri alma için oyun kapalıyken `R25/before/` içindeki eski `R23Guard.dll` ve `AndromedaCare.dll` dosyalarını geri koy, `zz_R25_Dedup.restockblacklist` ve `zzz_R25_Dedup.cfg` dosyalarını arşive taşı ve `veri/yerel-yamalar.tsv` özetlerini doğrula. Sıradaki adım: kullanıcı izin verdiğinde K01 başlık kuralı uygulanmış yeni kayıt kopyasıyla tek değişkenli CKAN canlı doğrulaması (`R25/check.py`, `R23/check.py`, `R24/check.py`, `R25/measure.ps1`).

## R26 · 31 Aralık 2026 · Codex · çevrimdışı

Helium'un 6 dosyası yerelde kalmıştı. R25 çalışması 0553e8e ile ayrı kaydedildi. R25 kaynaklarından yeniden derlenen sahte nesne testlerinde 48 koruma ve 1042 temizlik kontrolü geçti. 12 doku için aynı içerikli kopya doğrulandı. Bunların 11'inde yerel model veya önbellek referansı bulunmadı. Kalan normal haritasını beş model kullanıyor. R25 yönlendirmesi ve dışlama listesi beraber tutulmalı. Canlı doğrulama yapılmadı.

Andromeda GameData içine eklenen iki dosya:
- zz_R26_Fairings.restockblacklist. NearFutureLaunchVehicles içindeki 5 m kaporta için gold, metal, silver, orange kopyaları. 5.593.024 bayt. Dört ReStock karşılığı SHA256 eşit, son önbellekte hem mainTextureURL hem FairingsTextureURL ReStock yolunda. Önceki günlükte her iki kopya da yüklendi. Kaynaklar silinmedi. R25 ile toplam 45.741.509 bayt aday. Bu değer RAM veya VRAM ölçümü değildir.
- R26ProfileGuard.dll. ScienceAlert 1.9.20.5 için derleme kimliği kontrollü Harmony koruması. 27 Aralık günlüğünde FLIGHT → FLIGHT geçişlerinin üçünde de 21, 25 ve 24 ms sonra ActiveProfile çağrısı hata verdi. OnDestroy yönetici referansını siliyor. Yönetici yokken veya Unity tarafından yok edilmişken getter için varsayılan null dönüşü, diğer durumlarda orijinal yöntem. Profil oluşturmaz veya değiştirmez. Diğer çağıranların null davranışı ayrıca kontrol edilmeli. Kaynak https://github.com/linuxgurugamer/ScienceAlert/blob/7ef6f76f40a256124d7ee328b6587bd39191f3f4/Source/ScienceAlert.ProfileData/ScienceAlertProfileManager.cs

R26/Profile.cs gerçek oyun referanslarıyla derlendi. Test.cs ve StubProfile.cs ile 100 sentetik yaşam döngüsü geçti. Harmony gerçek çalışma testi yapılmadı. KSP, CKAN ve diğer uygulamalar açılmadı. Samanyolu ve kayıtlar değişmedi. 15 seçili dosyanın hash kontrolü geçti. Geri alma için KSP kapalıyken yalnız iki R26 dosyasını hash eşleşmesi sonrası GameData dışına taşı.

Kullanıcı izin verdiğinde Andromeda laboratuvarında K01 Title kuralı ile başla. Üç hızlı yeniden yüklemede evaScience, evaReport ve crewReport ile normal bilim toplama ve profil geri dönüşünü denetle. [R26Profile] ready beklenir. R25/check.py ardından R26/check.py --live-log ile 16 dışlama, 5 yönlendirme ve yeni önbelleği kontrol et. Eski günlük ve önbellek özellikle reddediliyor. VAB içinde beş tankın yüzeyleri ve dört kaporta çeşidini incele. Bellek ve FPS kazanımı henüz bilinmiyor. Jool halka gölgeleri, RVA ve V4/V5 ayrımı açık.

## R27 · Andromeda bellek ve yükleme düzeltmeleri · 31 Aralık 2026

Yalnız dosya çalışması. Son oyun günlüğü önceki sürüme ait. R23–R27 birlikte oyunda doğrulanmadı. Samanyolu ve kayıtlar kapsam dışında. Yedi yeni dosyanın yolları ve SHA256 değerleri yerel R27/install.tsv ve depoda veri/yerel-yamalar.tsv içinde.

### Doku yükleme

ReStock üç listede 33 DDS için GameDatabase ön yüklemesini atlayacak şekilde ayarlandı. Bir yeni DDS dahil net aday 283.819.440 bayt (270,67 MiB). Bu sayı dosya uzunluklarından gelir. Ekran kartında, RAM'de veya diskte ölçülmüş kazanç yok. Kaynak doku silinmedi, çözünürlük ve efekt ayarı değişmedi.

- Bis anıtının modeli KSP/Emissive/Diffuse ile Bis_MonumentDIFF arıyor. Günlükte eksik. MAIN aynı içerikle DIFF adına kopyalandı. Bu eşleşme model ve dosya adlarından çıkarım. MAIN, GLOSS ve BUMP ön yüklemeleri dışlandı. EMISS korunuyor. Net 89.478.768 bayt. Diskte yeni kopya 44.739.384 bayt. Yüzey ve gece ışığını 4,6751 / 167,7366 yakınında kontrol et.
- Merbel'in 15 kaya dokusu 159.385.872 bayt. Önbellekte yalnız Parallax kaya ayarlarında kullanılıyor. Modelde adları yok. R19/first.log içinde 10 bağımsız yükleme izi var. [Parallax yüklemesi](https://github.com/Gameslinx/Parallax-Continued/blob/fc568d295dcb8f5fb1323fd59caac586b93ef3dc/Mod%20Source/Parallax/Scatter%20System/ScatterRenderer.cs) dosya yolunu [KSPTextureLoader](https://github.com/Phantomical/KSPTextureLoader/blob/5eacda8e60e6c0d60a94bf3651ba44abbc2d649b/src/KSPTextureLoader/TextureLoader_Texture.cs) ile açıyor. Asıl dosyalar yerinde. Uçuşta renk, normal ve parlama katmanlarını ayrıca kontrol et.
- Interstellar'ın MhTank4, MhRadialTank1, MhEngine1, MhEngine4, MagneticNozzle1 klasörlerinde 15 harita, 34.954.800 bayt. İsimler model, WarpPlugin ayarları, Interstellar.dll dizeleri ve ortak önbellekte bulunmadı. Modellerin istediği son dokuların eski yüklemesi ayrıca doğrulandı. VAB'da kontrol et.
- Doku yükleyicisinin asenkron geçici bellek eşiği 1536 MiB. Varsayılan sistem belleğinin yaklaşık onda biri, bu bilgisayarda tahminen 3190 MiB. [Yapılandırma](https://github.com/Phantomical/KSPTextureLoader/blob/5eacda8e60e6c0d60a94bf3651ba44abbc2d649b/src/KSPTextureLoader/Config.cs) ve [bellek yönetimi](https://github.com/Phantomical/KSPTextureLoader/blob/5eacda8e60e6c0d60a94bf3651ba44abbc2d649b/src/KSPTextureLoader/Utils/AllocatorUtil.cs). Eşik aşılmıyorsa etkisi olmayabilir. Tamponlar, son dokular ve oyunun diğer harcamaları kapsam dışında. Yükleme uzayabilir.

### Olaylar ve parçalar

Önceki günlükte kapanmış bileşenlerle ilgili 347 uyarı var. Aynı nesne tekrar sayılabilir. TarsierSpaceTech 228, Planetside 32, NearFutureElectrical iki bileşen için 32'şer, TweakScale 23. Tarsier OnDestroy içinde tekrar Add çağırıyor. TweakScale kaldırma kodu Destroy isimli yöntemde. R27EventCare.dll sadece Andromeda'da, sahne arayüzü hazır olunca iki saniye sonra üç olayda artık yaşamayan beş bileşen türünün tekli bildirimlerini kaldırmayı dener. Oyun ve mod derleme kimliği, tür, yöntem ve etkin bildirim kontrolü var. Mod DLL'leri korunuyor. 20 yapay nesne kontrolü geçti. Eski uyarılar yine kapanış sırasında görülebilir. Sonraki geçişte birikimi kontrol et.

KspiAirborneLaser ve kspieIXSLaser modellerinde LaserPowerAnim ve LaserRotate360Anim yok. Eski sürükleme hesabında toplam sekiz başarısız çağrı kaydı var. zzz_R27_Lasers.cfg sadece orijinal mesh ve MODEL değişikliği yokken dört eşleşmeyi kaldırıyor. LaserTransmitter her iki klibi içeriyor ve aynı kaldı. VAB'da güç iletimi, eylem grupları, parça geçişi ve sürükleme değerlerini test et.

### Doğrulama ve geri alma

R27/check_all.py eski önbellekte kaynakları ve dosya özetlerini denetledi. R27/run-tests.ps1 sahte olay testi. Oyun açma izni geldikten sonra kopya kayıt için K01 başlık kuralını uygula. CKAN Andromeda ile testten sonra R27 klasöründe python check_all.py --live-log çalıştır. Eski günlük reddedilmeli. R27EventCare ready ve kaldırma sayılarını, Tarsier ayarlarını, reaktör ve kondansatör arayüzünü, editörde varyant değiştirmeyi kontrol et. K03 karşılaştırmasında aynı sahnede süreç VRAM, sistem VRAM, özel RAM, boş RAM, açılış süresi ve p99 kare süresini ayrı kaydet. Önceki sıcak noktalar Bis geçişi ve rampa. Onaysız aktarım yok.

Geri alma için KSP kapalıyken yerel R27 klasöründe python deploy.py --dry-run ile yedi yolu ve özetleri kontrol et. python deploy.py --rollback sadece bu yedi yeni dosyayı R27/reverted altına taşır. Mod güncellemesinden sonra dosya kimliği değişirse işlem durur. Eski günlükler ve kurulum yardımcıları tarihsel kanıt. Tekrar kurulum komutu olarak kullanma.

## R28 · Codex · K03 · 31 Aralık 2026 · 49f1032 sonrası

Andromeda GameData/zz_R28_Orion.restockblacklist eklendi. Önceki günlükte yüklenmiş 10 Orion DDS için model, ayar ve ortak önbellekte ad bulunmadı. Net 22.371.168 bayt ön yükleme adayı. DCSS 5m için sekiz doku dahil dört boya seçeneğinin yolları korunuyor. ClickThroughBlocker ve TUFX kalıcı, FilterExtensions kendi aboneliğini kaldırıyor. Bu üç adayda yeni sızıntı doğrulanmadı. KSP açılmadı, kayıt ve ana oyun kapsam dışında. RAM, VRAM ve kare süresi ölçülmedi. R28/check.py geçti. İzin sonrası yeni günlükle python check.py --live-log ve VAB içinde Centaur ile Delta IV renk, parlama ve normal haritalarını denetle. Geri almak için oyun kapalıyken yalnız bu listeyi özeti eşleşirse GameData dışına taşı.

## R29 · K03 · 31 Aralık 2026 · Codex

Sadece Andromeda/GameData/R29Models.dll eklendi. Oyun, CKAN ve kayıtlar açılmadı. Deney-01 kapsam dışında. Bu sürüm henüz canlı doğrulanmadı.

Kurulu GameDatabase.GetModel aramadan sonra Instantiate çağırıyor. GetModelPrefab aynı listede aynı adlı modeli kopyalamadan döndürüyor. Parallax.ConfigLoader.PerformAdditionalOperations üç modelin varlığını denetliyor. Scatter.CalculateSqrLargestBound sadece tepe noktalarını okuyor. ScatterRenderer.Prerequisites üç ayrıntı düzeyinde de önce modeli kopyalayıp mesh alıyor, ardından ikinci bir mesh kopyası oluşturuyor. Renderer kapanırken son kopyaları temizliyor. İlk model kopyalarının bu yöntemlerde açıkça temizlendiğini göremedik. Kalıcı sızıntı miktarı bilinmiyor.

R29Models, yalnız kurulu oyun ve Parallax derleme kimliklerinde bu üç yöntemin 3+1+3 çağrısını Harmony ile bellekte değiştirir. Modeli doğrudan okur ve gereken dört yerde sharedMesh kullanır. Render için üç ayrı Instantiate ve Destroy aynen korunur. Ana model üzerinde yazma veya silme yok. Menzil, yoğunluk, malzeme ve doku ayarları aynı. Mevcut önbellekte 40 gök cisminde 428 Scatter tanımı var. Bu rakam gerçek çağrı veya tasarruf ölçümü değildir. Kaynak karşılaştırması [ScatterRenderer](https://github.com/Gameslinx/Parallax-Continued/blob/fc568d295dcb8f5fb1323fd59caac586b93ef3dc/Mod%20Source/Parallax/Scatter%20System/ScatterRenderer.cs) ve kurulu DLL incelemesi R29/il.ps1.

R29/Mock.cs ile 28 sentetik denetim geçti. R29/check.py R27 ile R28 kontrollerini doğru klasörde çalıştırır. Önceki günlük yeni test sayılmaz. İzin sonrası CKAN Andromeda açılışında R29/check.py --live-log ile üç eşleşmeyi doğrula. K01 başlık kuralıyla ayrı kopyada K03 rotasını tekrarla. Lapat, Ovin, Bis ve Merbel'de model, gölge, çarpışma, yakın ve uzak geçişleri karşılaştır. Aynı araç ve kamera ile süreç RAM, VRAM ve kare sürelerini yaz. Geri almak için KSP kapalıyken R29/install.tsv hashini doğrula ve sadece R29Models.dll dosyasını GameData dışına taşı.

R29/count.py 71 atmosfer kaydında 19 farklı tanım, 52 birebir tekrar ve 73.554 bayt tekrarlı metin buldu. Bunun 52 ayrı GPU tahsisi olduğu gösterilmedi. V4 ve V5 bulut katmanlarının içerikleri de farklı. Her iki grup korundu.

## R30 · K03 · Codex · 31 Aralık 2026

Andromeda GameData içine yalnız R30Reuse.dll eklendi. KSP ve CKAN açılmadı. Kayıtlar ve Samanyolu kapsam dışı. Beklenen etki geçici dizi tahsisleri ve çöp toplama yükü üzerinde. FPS, kalıcı sızıntı ve VRAM etkisi ölçülmedi.

- FreeIVA MeshCutter2.GetPlanesFromTool içinde her üçgen için üç köşe dizisi, dört indeks dizisi erişimi vardı. Kalan iki indeks erişimi döngü dışındaydı. Yama aynı kesme işlemi içinde iki diziyi birer defa okur. Düzlem hesabı ve Distinct aynı kalır.
- Kopernicus.Utility.CopyMesh sekiz kanalın değerlerini aynı sırayla doğrudan aktarır. Okunamayan, eksik veya aynı kaynak-hedefte orijinal yönteme döner. SerializeMesh altı diziyi uzunluk ve içerik için ikişer kez almak yerine mevcut yerel değişkenleri kullanır. Disk yazma sırası korunur. Kariyer kaydıyla ilgili bir değişiklik yok.
- Atmosphere.CloudsRaymarchedVolume.EvaluateDensityValue bulut eğrisinin boşluk kontrolünde keys dizisi yerine length kullanır. Eğri değerlendirmesi, çözünürlük ve katmanlar korunur.
- Harmony yamaları Andromeda yoluna, oyun ve mod derleme kimliklerine bağlı. Kod akışı değişirse yöntem atlanabilir. Orijinal DLL'ler yerinde. R30/details.txt kurulu sürümün inceleme çıktısı. Test.cs ve Stubs.cs ile 66 sentetik kontrol geçti. Dinamik yöntemlerde kısa örnek komut dizileri kullanıldı. Oyun motoru veya gerçek Harmony oturumu test edilmedi.
- R30/check.py önceki testleri de çağırır. KSP kapalıyken geri alma için R30/install.tsv ile özeti karşılaştırıp yalnız R30Reuse.dll dosyasını GameData dışına taşı. Önceki raporlardaki sayılar kontrol çıktısı, yeni kazanç olarak toplama.
- Kullanıcı izin verdiğinde K01 başlık kuralına uygun kopya ve CKAN Andromeda ile aç. R30/check.py --live-log dört kanca işaretini arar. İşaretler gerçek performans kanıtı değildir. İlk açılışta gezegen geometri önbelleği ve yükleme hataları, kabinde kapı ve geçişler, Kerbin ve Lapat bulutları, K03 sahne turunda özel RAM ile p99 kare süresi karşılaştırılmalı. Özellikle InvalidProgramException ve Harmony hatası denetlenmeli.

## R31 · K03 / K05 · Codex · 31 Aralık 2026

Sadece Andromeda GameData altında üç ek dosya. KSP ve CKAN açılmadı. Kayıtlara ve Deney-01'e erişilmedi. Yeni VRAM ölçümü yok. Yerel R31/il.txt ve refs.ps1 ile kurulu sürümlerin kaynak sahipliği incelendi.

- R31Lifetime.dll yalnız Andromeda ve denetlenen mod derlemelerinde çalışır. Atmosphere.CloudsRaymarchedVolume.Remove iki özel 3B RenderTexture alanını açıkça bırakmıyor. Katman kaldırıldıktan ve volumeHolder boşaldıktan sonra baseNoiseRT ve curlNoiseRT için gecikmeli Destroy çağrılır. O anda aktif çizim hedefi atlanır. Scatterer su altı efektleri kendi materyallerini ve dokularını oluşturuyor. İki OnDestroy sonrasında özel efekt kaynakları bırakılır. Maske komut tamponu yalnız bağlantı koptuysa serbest bırakılır. Kaynakların Unity tarafından zaten toplanıp toplanmadığı ve sahne geçişi etkisi belirsiz. Tests.cs ile dokuz sentetik kontrol geçti.
- zzz_R31_Ocean.cfg yanlış yola sahip Gurdamma, Merbel ve Puf için toplam 12 ayar kaydını kurulu StockScattererConfigs/Planets/Caustics.png dosyasına yönlendirir. Eve'nin boş yolu korunur. Etkinleşen efektlerin kendi maliyeti olabilir.
- zz_R31_Artwork.restockblacklist iki MagneticNozzle1 ve bir RCSTankSM500 PNG ön yüklemesini hedefler. Adları WarpPlugin modellerinde, ayarlarında, DLL dizelerinde ve ortak önbellekte bulunmadı. Üçü önceki günlükte Load Cached PNG Texture satırlarında mevcut. Piksel başına dört baytla 36 MiB ham boyut, gerçek GPU tüketimi bilinmiyor. Dosyalar yerinde.
- R31/check.py önceki zinciri denetler. Geri alma için KSP kapalıyken R31/install.tsv özetlerini karşılaştır, yalnız bu üç dosyayı GameData dışına taşı. Oyun izni geldiğinde CKAN Andromeda ve K01 kopya kayıt kuralı. Yeni günlük ile R31/check.py --live-log ve görsel kontrol gerekli. VAB'da motor ve RCS tankı, sulak dünyalarda su altı ışığı, bulutlar, harita ve tekrar uçuşlar kontrol edilmeli. K03 ile aynı sahne ve yükseklikte tekrarlı süreç VRAM, sistem VRAM, p99 ve eksik doku hatalarını ölç. Yama işaretleri görsel ve bellek doğrulaması yerine geçmez.

## R32 · K03 · 31 Aralık 2026 · Codex

Andromeda GameData/zz_R32_Scatterer.restockblacklist eklendi. PromisedWorlds/Misc/SunFix.cfg kendi PWFlare efektini seçiyor. Birleştirilmiş Scatterer_sunflare boş. Eski dört PNG halen önceki yükleme günlüğündeydi. İki su altı PNG'sini Scatterer kendisi dosyadan okuyor (R31/il.txt). Altı orijinal dosya diskte kaldı. Özetleri R32/files.tsv içinde.

R32/check.py ile KSPCommunityFixes TextureCache gerçek dosyaları üzerinden çevrimdışı filtre karşılaştırması. R31 ve R32 için seçili dokuz girdinin toplamı 14.893.056 bayt, R31 dışlamasıyla 5.455.872 bayt, R32 de uygulanınca bu grupta sıfır. R31 için önceki 36 MiB ham RGBA8 hesabı yerine gerçek disk önbelleği 9 MiB. R32 ek fark 5,20 MiB. Bu sayılar filtre simülasyonuna ait, oyun süreci ya da GPU ölçümü yok. Önbellek silinmedi.

R32/Loop.cs sentetik döngüsü R30Reuse.Cutter kodunu değiştirilmeden kullanır. Dizi uzunlukları ile denetim toplamı, dört boyutta aynı. 1024 üçgenli örnekte dizi okuma sayısı 7170'ten 2'ye indi. Sonuç R32/result.txt. Tam Unity geometri veya zaman testi yapılmadı.

KSP kapalıyken geri alma için R32/install.tsv özetiyle eşleşen tek ek listeyi GameData dışına taşı. Kullanıcı izin verdiğinde CKAN Andromeda ve K01 kopya kuralı. Yeni günlükte R32/check.py --live-log, Güneş parlaması ve su altı ışığı kontrolü gerekli. Sonraki mod güncellemesinde yolları tekrar denetle.
