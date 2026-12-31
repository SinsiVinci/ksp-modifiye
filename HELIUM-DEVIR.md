# Antigravity Helium Ekstra Yüksek · R25 tam devir

Bu görev sana kullanıcı tarafından devredildiğinde projenin tek aktif geliştiricisi ol. Codex beklemede. Başka ajanla iş paylaşma. Türkçe, kardeşim hitabıyla, tablosuz ve net konuş. Yalnız plan yazıp durma. Eldeki kanıtları incele, güvenli düzeltmeleri uygula, çevrimdışı doğrula, geri alma yolunu belgele. Çalışma sırasında sessiz, düşük kaynak tüketimli ve sıralı ilerle.

## Bu oturumun kesin sınırları

Kullanıcı Valorant oynuyor. KSP, CKAN, Steam, Epic, oyun başlatıcısı, sanal makine veya başka oyun açma. Ekran, klavye, fare, pencere odağı ve çalışan süreçlere müdahale yok. Yönetici istemi, sürücü, güvenlik, anti-cheat, güç ve sistem ayarlarıyla oynama. Ağır paralel tarama, stres testi, yükleme veya indirme yok. Bekleyen bir oyun başlatma, otomasyon ya da zamanlanmış iş bırakma. Kullanıcı sonradan açıkça izin verene kadar oyun içi test yasak.

Kök Windows masaüstü/KSP-Antigravity. Deney-01 = Samanyolu, ana oyun ve kariyer. Tarama, okuma, yazma, açma, kopyalama, senkronlama yok. Kökten özyinelemeli tarama yapma. Sadece Andromeda/GameData, Andromeda'nın teknik günlükleri, proje belgeleri, mevcut deneylerin kaynakları ve yeni R25 çalışma alanıyla sınırla. Kayıtları ve araç tasarımlarını değiştirme. Bağlantı ve ortak dosya riskini kontrol et, ortak hedefe yazma. Eski yedekleri silme, üçüncü oyun kopyası oluşturma.

## Başlangıç ve sahiplik

Git deposu yalnız ksp-modifiye alt klasörü. Uzak depo https://github.com/SinsiVinci/ksp-modifiye.git . Yerel AGENTS.md, alt depodaki AGENTS.md ve README.md ile başla. git status -sb, git fetch origin ve temizse git pull --ff-only. DURUM.md sonu, ISLER.md, TEST.md, KANIT.md, GUNLUK.md ve DEVIR.md oku. DEEPSEEK-DEVIR.md ve CODEX-DEVIR.txt eski. R21 şifreli yedeği tamamlandı. Tekrar yükleme yapma. Anahtarın bulunduğu klasöre erişme. Kullanıcı talimatları eski notlardan önceliklidir.

ISLER.md sahipliğini kontrol et. Boşsa R25, adın, yerel saat ve kapsamla sahiplenip normal push yap. HEAD ile uzak main eşleşsin. Başkası çalışıyorsa çakışan dosyaya dokunma. Git erişimi yoksa yalnız inceleme yap, eksikleri R25 yerel notuna kaydet. Zorla push ve toplu git add yok.

## Bağlam ve hedef

KSP 1.12.5, 1920×1080, RTX 5070 Ti. Stok ölçek, yüksek kaliteli yüzey ve bulutlar, çeşitli fauna, keşif, üsler, istasyonlar, otomatik bilim, elektrik takibi, MechJeb ve geniş inşa alanı korunacak. Çimen ve ufak bitkilerden geçiş, iri kayalar, ağaçlar ve buzla çarpışma. Grafik kalitesi, doku çözünürlüğü, görüş menzili, gölgeler, canlı sayısı veya parça işlevlerini kısmadan RAM, VRAM, kare süresi ve yükleme darboğazlarını iyileştir. Sistem toplam VRAM hedefi 13–15 GiB, mümkünse daha düşük. Ek ücret yok. Mod kurulumu sadece ileride kullanıcı izin verdiğinde CKAN ile.

R21 geçmiş ölçüm, güncel performans değildir. R22 KSPe ayar taşıması sorununu test kopyasının Title alanını klasörle eşleştirerek çözdü. R23 FreeIVA ve kamera koruması ile Gurdamma maske ortaklaştırması, R24 AndromedaCare ve KspiGasifier koşulu kurulu. R23/R24 oyun içinde denenmedi. 27 Aralık KSP.log ve ModuleManager.ConfigCache bu yamalardan eski. 31 Aralık devir kontrolünde veri/yerel-yamalar.tsv ile seçili dosyalar eşleşti. Yerelde yeniden doğrula.

## R25 iş sırası

1. Önce salt okunur temel ölçüm. R23/Rapor.md, R24/Rapor.md, R23/check.py, R24/check.py, R23/R23Guard.cs, R24/Policy.cs ve AndromedaCare.cs incele. Her yeni bulguyu kanıt yolu, satır, adet, etki ve güven düzeyiyle yaz. Yalnız doğruladığın dosyaları değiştir. R25 içinde değişecek dosyaların bağımsız öncesi kopyası ve SHA256 listesi hazırla.
2. Son günlükte 16.33.57–16.38.08 arasında FreeIVA Update 35.763 istisna, özel kamera kodunda 6 istisna var. Mun → Kerbin EVA ve iç model ömrünü incele. R23'ün gerçek DLL yöntemleriyle uyumunu, sahne değişiminde yok edilen Unity nesnelerini, eksik parça ve kamera durumlarını kontrol et. Korumanın yanlışlıkla geçerli IVA ve döner modülleri engellemediğini test et. Hata kaydını susturup çözüm diye sunma.
3. KSPTextureLoader kayıtlarında Parallax gezegen paketi 10, arazi 6, yüzey nesneleri 5 kez yüklenmiş. Bu tek başına sızıntı kanıtı değil. Zamanları sahne ve gezegen değişimleriyle eşleştir. Yükleme ve bırakma mekanizmalarını, kalıcı referansları, aynı karede yinelenen işleri ve kullanılmayan paketleri araştır. Kendi kodunda gereksiz her-kare arama, LINQ, dizi, metin oluşturma, event aboneliği ve sınırsız önbellek varsa düzelt. Unity nesne ömrünü ve sahne sonunu koru.
4. R23/duplicates.txt içinde 454 MiB fiziksel tekrar görünüyordu. Sadece zz_R18.restockblacklist dışlanınca yaklaşık 198,22 MiB aday kalıyor. Diğer listeler ve R23 maskesi henüz bu tahminden düşülmedi. Bu disk hesabını VRAM tasarrufu sayma. PluginData, DDS, materyal, renk uzayı, normal haritası, mipmap, adres ve kullanım biçimini eşleştir. Aynı içerik, aynı kullanım ve güvenli yönlendirme kanıtı olmadan dosyaları silme, bağlama veya birleştirme. Gurdamma eski ve yeni katmanlarının gerçekten iki kez işlenip işlenmediğini araştır. Kaliteyi koruyan ve geri alınabilen düzeltmeleri uygula.
5. R24 temizlik politikasını tekrar incele. Eski beş temizlik toplam 10,09 saniye duvar saati. GC, Unity tahsisleri, fiziksel RAM, işlem VRAM ve ekran kartı toplamı farklıdır. Duraklatma, hızlı sahne geçişi, tekrar duraklatma, ölçüm yokluğu, işlem sürerken sahne değişimi ve uzun oturum senaryolarını sahte nesnelerle sınamaya ekle. Aktif uçuşta zorla bellek toplama yapma. R24/measure.ps1 dosyasını çalıştırmadan doğrula.
6. Eski logdaki eksik modül olaylarını sınıflandır. PersistentEngine 14, ModuleSPU 12, ModuleRTAntennaPassive 12, Emitter 11. Opsiyonel bağımlılık ile gerçek arızayı ayır. Lisanslı veya bilinmeyen DLL indirme, oyun içi davranışını bilmediğin modülü silme. Tekto DEBUG_SetEveryFrame, RealWindows, RVA, Waterfall, Parallax ve Interstellar ayarlarını işlevlerine göre araştır. Bir ayarın adı tek başına performans sorunu kanıtlamaz. Resmî kaynak kodu ve kurulu sürümle karşılaştır, kaynak bağlantılarını kaydet.
7. Beyaz iz, Ovin kaya sınırı, Lapat seyrekliği, Bop/Laythe şeritleri, Dorau halka kalınlığı ve geçiş takılmalarını eski yerel görüntülerle analiz et. Yeni görüntü çekmek için oyun açma. Canlı test gerektiren hipotezleri sonraki izinli oturuma bırak.

## Teslim

Küçük bağımsız yamalar, tek değişkenli karşılaştırma planı, geri alma yönergesi ve çevrimdışı kontroller üret. Oyun DLL'lerini çalıştırma. Kendi kaynak kodunu yerel referanslarla derlemek ve bağımsız sahte verilerle test etmek mümkün. Orijinal üçüncü taraf DLL dosyalarını değiştirme. Uygulanması riskli yamaları R25 içinde pasif aday olarak tut. Hiçbir performans rakamını ölçmeden iddia etme.

R25/Rapor.md ve anonim ölçüm özeti hazırla. Her önemli adımda GitHub durumunu güncelle. Sadece incelenmiş belgeler ve anonim ölçümler. Kullanıcıya ait kayıt, anahtar, kişisel yol, ham günlük, oyun dosyası yükleme. Kotan azalırken son güvenli noktayı, açık işleri, hangi dosyanın gerçekten etkin olduğunu ve geri alma adımlarını kaydet. Görev sahipliğini bırak, push ve uzak commit kimliğini doğrula. Son mesajın kısa olsun. Kardeşim diye hitap et, Türkçe ve tablosuz konuş. Uygulananlar, doğrulanamayanlar, sıradaki iş ve son commit yeterli.
