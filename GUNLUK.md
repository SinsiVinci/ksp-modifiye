# Gelişim geçmişi ve oturum günlüğü

## 24–26 Aralık 2026 · İlk üç aşama
- A, Epic İngilizce stok içerik manifestinden hesaplandı. 0 üçüncü taraf CKAN paketi, 358 parça kimliği ve 2811 GameData yolu. 2749 dosya hash eşleşti, 62 önizleme farklı. Aktif Epic klasörü temiz stok kabul edilmedi.
- B, kullanıcının önceden geliştirdiği Volumetric. 102 paket, 1395 parça, 17484 yol. EVE, StockVolumetricClouds, Scatterer, Parallax, ReStock, Waterfall, MechJeb, gelişmiş güç, ısı ve itki altyapısı. Bunları sonraki ajanlar eklemiş gibi sayma.
- C, o tarihteki Samanyolu. 148 paket, 1660 benzersiz parça, 24815 yol ve 100 filo tasarımı. Net 265 ek parça içinde StationPartsExpansionRedux 112, PlanetaryBaseInc 70 ve Benjee10_MMSEV 45. Filo sayısı uçuş sertifikası değildir. Stok A dosyalardan, B ve C ModuleManager önbelleğinden sayıldı. Kullanılabilir teknoloji sayısı farklı olabilir.
- Eski Keşif ve Deney-01 deneylerinden sonra kullanıcı Deney-01'i ana oyun seçti. Daha önce ana sayılan Volumetric artık referans geçmişidir. Yeni çalışmalar yalnız Andromeda'da.

## R13–R17
Kariyer kopyası, EVA, takip merkezi, Mun ve normal çıkış testleri. R13 yerel DLL yamaları, BuildManager ve TSTMenu çalışmaları. R14–16 Parallax, ReStock, Planetside, MechJeb, Scatterer ve Astrogator korumaları. O dönemde derlenmeyen parçalar 8'den 1'e indi. R16 normal çıkışta yalnız beklenen yükleyici sonlandırması görüldü. R17 istasyon, iç mekân, RealWindows, arayüz, TextureReplacer yüzleri ve Promised Worlds sistemleri. İkinci gökyüzü çakışması için yerel ayarlar uygulandı. Tüm videoların eksiksiz taklidi doğrulanmadı.

## R18–R19 · Andromeda
R18 Parallax fizik ve 81 bölgesel varyant denemesi. İlk ölçümlerde Bop ve Laythe isabeti yoktu. R19 küçük bitkilerden geçiş ve iri nesnelerle temas ayrımı, Bop ve Laythe çarpışma deneyleri, Interstellar olay aboneliği müdahalesi ve AndromedaCare. Kurulu Interstellar.dll yerel R19/patched.dll ile eşleşiyor. Tüm sızıntıların bittiği çıkarılamaz. R19 öncesi ayarlarla güncel dosyaları karıştırma.

## R20 · 27 Aralık
81 eski tekrar çıkarıldı. 46 Kerbin dışı dünyaya 85 model yolundan 377 bölgesel tanım, 55 saldırı tanımı. Toplam 47 biyosfer, 484 yaşam tanımı. Küçük türlerde 8 kat, büyüklerde çoğunlukla 20–30 m hedef. Gerçek ölçüler değişiyor. 239 Parallax dağılım kuralı, bitkilerde hedef +%38, sert nesnelerde +%12–22, Nissee 0,64 çarpanı. Tekto 44 canlı/8 tür, Eve 41/12. Ovin ve Lapat doğrudan yerleştirmede zemin sorunu. Bis'te geçiş görüntüsü şüpheli.

## R21 · 27 Aralık
Dorau uyumluluğu, araçla kademeli iniş, dik kamera ve bellek ölçümü. Ayrıntı DURUM.md. Laboratuvar arşivlendi. Ana oyuna aktarılmadı.

## Devir · Codex → sonraki ajan
Boş GitHub deposu kuruldu. Andromeda CKAN kayıt defterinde 148 paket. B ile karşılaştırıldığında 50 yeni, 4 eksik kimlik. DiRT, LunaCompat, LunaMultiplayer, ThroughTheEyesOfaKerbal eski listede olup güncel CKAN listesinde yok. Yeniden kurma talimatı değildir. Bu devir oturumunda oyun çalıştırılmadı. Sonraki adım K01, sahibi yok.

## 27 Aralık 2026 14.42 · OpenCode / DeepSeek · R21 aktarım doğrulaması ve K01 sahipliği
- Önceki commit a50514e. DEEPSEEK-DEVIR.md ve AGENTS.md okundu. Yerel ksp-modifiye main ile eşit ve temizdi.
- Yedek yükleyicisi çalışmıyordu; upload.log son satırı COMPLETE ve 17 varlık veriyordu. İkinci yükleme başlatılmadı, publish.py/pack.py/scan.py çalıştırılmadı.
- GitHub API: r21-andromeda-20261227 taslak değil, ön sürüm değil, 2026-12-27T11:02:51Z yayımlanmış, 17 varlığın tamamı uploaded. ANAHTAR.txt yerelde kaldı.
- R21 aktarımı kapandı. K01 sahipliği ISLER.md'ye işlendi. Oyun ve CKAN süreci çalışmıyor.
- Oyun öncesi K01 incelemesi 14.5x: Andromeda CKAN kaydında DistantObject 2.2.1.8; resmi sürüm kutusu SHA256 eb32c6ea... CKAN indirme özetiyle aynı. Kutudaki ve yerel DistantObject.dll aynı f7e91744... Kutunun CHANGE_LOG.md 2.2.1.8'de #65 düzeltmesini yazıyor; ancak DLL kendini 2.2.1.7 /L bildiriyor ve düzeltme commiti 772506589f'in OnFlightReady metodunu içermiyor. Paket eski DLL taşıyor.
- R20/R21 loglarında R19-Test geçmiyor; R20-Lab ve R21-Lab kullanılmış. R19-Test/AddOns/DistantObject klasörü 12.23.31'de yeniden oluşturulmuş, Settings.cfg 19061cfe... yedekle aynı. Sıradaki: R22-Lab kopyasında canlı varlık ve hash ölçümü.

## 27 Aralık 2026 15.1x · OpenCode / DeepSeek · K01 tamamlandı
- K01 yeniden üretimi R22-Lab kopyasında yapıldı. R19-Test'in 15 dosyası R22/Kayit olarak yedeklendi; ilk yeniden üretim kopyası R22/Lab-repro'da korundu.
- İlk canlı oturumda 15:03:17.398'de KSPe kaynak R19-Test/AddOns/DistantObject/Settings.cfg ve klasörünü sildi; lab Settings.cfg 19061cfe... aynı kaldı. KSP.log DistantObject 2.2.1.7 /L ve KSPe.Light.DOE 2.5.5.3 yüklüyor.
- Kök neden: KSPe.IO.HierarchySave<T>.Migrate eski yolu HighLogic.CurrentGame.Title'dan türetiyor; kopya kayıt klasörü R22-Lab iken Title R19-Test (CAREER) kaldığı için Directory.Migrate R19-Test/AddOns/DistantObject'ı R22-Lab'a kopyalayıp kaynağı sildi. İnceleme KSPe RELEASE/Light/2.5.5.3/DOE (cd514f5c...) kaynağında doğrulandı.
- R19-Test 15/15 dosya R22/Kayit'tan geri kondu. R22-Lab yeniden temiz kopyalandı; 8 sfs dosyasındaki üst düzey Title R22-Lab (CAREER) yapıldı. Mod kaldırılmadı.
- İki temiz kapanış: oturum 2 (PID 21264, 15:11:13-15:12:02) ve oturum 3 (PID 21544, 15:13:58-15:14:48). Her ikisinde kaynak 15 dosya, 8 sfs ve Settings.cfg 19061cfe... hash farkı sıfır; watcher 15:09 sonrası R19-Test olayı yazmadı.
- R22Probe.dll Andromeda/GameData/R22Probe'dan çıkarıldı (ADC6F774... R22/R22Probe.dll ile aynı); R22-Lab R22/Lab-after altına taşındı. CKAN ve watcher kapatıldı; süreç kalmadı.
- Gelecek kopya kayıtlar için kural TEST.md'ye eklendi: kopyanın tüm sfs dosyalarındaki Title klasör adıyla aynı olmalı. K01 kapandı, sıradaki açık görev K02.

## R23 · 30 Aralık · Codex
DeepSeek R22 sonrası dosya incelemesi. R21 aktarımı doğrulandı. FreeIVA ve kamera koruması ile Gurdamma ortak maske yaması Andromeda içine kuruldu. 24 birim kontrolü geçti. Oyun açılmadı. K02/K03 açık. R23/Rapor.md ve DURUM.md sonuna bak.

## R24 · Codex · 31 Aralık
Yalnız dosya çalışması. AndromedaCare zamanlaması ve isteğe bağlı parça koşulu uygulandı. Geri alma ve ölçüm R24/Rapor.md içinde. R23 ve R24 oyun testi bekliyor. K02/K03 açık.

## R25 devir hazırlığı · 31 Aralık 2026
Codex tek geliştirici olarak Helium'a devrediyor. R25 sahiplenilmedi. Önce HELIUM-DEVIR.md oku. Oyun kapalı kalacak. Seçili R24 dosya özetleri eşleşti. Yeni oyun değişikliği yapılmadı.
