# Görevler · R23 ve R24 doğrulaması

**Aktif sahip: Antigravity Helium (R25, başlangıç: 2026-12-31 11:57, yalnız çevrimdışı inceleme/geliştirme — Valorant açık, KSP/CKAN/ekran müdahalesi yasak, Samanyolu korunuyor).** K01 tamam. K02/K03 açık. R23 ve R24 oyun testi bekliyor. R25 kapsamında: R23/R24 denetimi, FreeIVA/kamera uyumu, KSPTextureLoader/Parallax tekrarlı yükleme analizi, tekrar eden dokular ve Gurdamma maskeleri, R24 temizlik politikası ve sahte testler, eksik modül sınıflandırması, Tekto/RealWindows/RVA/Waterfall/Parallax/Interstellar incelemesi ve eski görsel analiz.

## K01 · Öncelikli · DistantObject ayarının kaybolması · tamamlandı
R20 ve R21 sonunda Andromeda/saves/R19-Test/AddOns/DistantObject/Settings.cfg eksildi. Her iki sefer yedekle eşlendi. Kayıt kaybı olduğuna dair kanıt yok. Önce oyunu açmadan R20 ve R21 loglarını, DistantObject sürümünü ve yapılandırma geçişini incele. Aynı dosyanın oyun açılışı, menü, kopya kaydın açılışı, sahne değişimi ve kapanıştaki varlığını ölç. Kullanıcının kaydı üzerinde deney yapma. Yeni laboratuvar kopyasında yalıtılmış biçimde yeniden üret. Başarı iki kapanışta kaynak dosyaların ve tüm sfs dosyalarının hash farkı sıfır. Bir modu toptan kaldırma.

Ara durum 27 Aralık 14.5x: CKAN 2.2.1.8 kaydının resmi kutusu ve yerel DLL aynı (SHA256 f7e91744...). Buna karşın DLL kendini 2.2.1.7 /L bildiriyor ve yukarı akış 772506589f düzeltmesindeki OnFlightReady metodunu içermiyor. Yani CKAN paketi düzeltmeyi değil, eski DERLENMİŞ DLL'i taşıyor. R20/R21 loglarında yalnız R20-Lab/R21-Lab geçiyor; R19-Test loglarda yok. R19-Test/AddOns/DistantObject 12.23.31'de yeniden oluşturulmuş. Sıradaki adım R22-Lab kopyasıyla yalıtılmış canlı ölçüm.

Sonuç 27 Aralık 15.1x: K01 tamamlandı. Neden KSPe.Light.DOE 2.5.5.3 HierarchySave<T>.Migrate: eski yolu kaydın Title alanından, hedefi gerçek klasör adından türetiyor; kopya kayıtlarda Title klasörden farklıysa kaynak saves/<Title>/AddOns/DistantObject hedefe kopyalanıp siliniyor. R20/R21/R22-Lab kopyalarının Title'ı R19-Test (CAREER) kalmıştı. R19-Test R22/Kayit yedeğinden 15/15 aynı geri kondu; R22-Lab kopyasının 8 sfs dosyasındaki üst düzey Title R22-Lab (CAREER) yapıldı. İki temiz kapanışta oturum 2 ve 3'te kaynak 15 dosya, 8 sfs ve Settings.cfg 19061cfe... hash farkı sıfır. Mod kaldırılmadı; Andromeda GameData'da kalıcı değişiklik yok; R22Probe çıkarıldı, R22-Lab R22/Lab-after altına arşivlendi. Ayrıntı R22/Rapor.md, veri/R22.csv. Not: kopya kayıt açmadan önce tüm sfs dosyalarındaki Title klasör adıyla eşitlenmeli.

## K02 · Kamera, beyaz iz ve fırlatma rampası
R21/Ovin-Kamera10.png ve Lapat-Kamera10.png ile Lapat-Yakin.png karşılaştır. İz aralıklı. Aynı yerde motorlar kapalıyken sabit kamera ve farklı açıyla seri görüntü al. Efekt, çarpışma, ışık, araç ters dönmesi ve kamera mesafesini ayrı ayrı kontrol et. R21 başında ters açıdan sonra SpaceCenterBuildingCollider.OnMouseOver 1577 ve OnMouseExit 1 istisna. Korelasyon var, neden kesin değil. Yeni oturumda negatif açı kullanmadan tekrar say. Logları susturma.

## K03 · Geçiş ve VRAM
KSC → Ovin → Lapat → Bis → Dorau → Ovin → Lapat turunu aynı araç ve aynı ayarlarla karşılaştır. İlk yüklemede 15,16 GiB, Bis geçişinde 1598 ms kare. En az 30 dakika, 3 döngü hedefle. Toplam ve süreç VRAM ayrı. Windows boş RAM, ısınma, p99 kare süresi ve en kötü kareyi raporla. R19/Care.cs duraklama ve KSC temizliğini önce incele. Sık zorunlu GC ile takılma üretme. Görünür kaliteyi azaltmadan 13–15 GiB hedefi. Aynı noktada giderek büyüyen bellek ve düşük boş RAM varsa dur.

## K04 · Yüzey ve halka
Ovin-Kamera500 karesindeki kaya sınırını, Lapat'taki seyrek zemini, Bop ve Laythe çizgilerini 10/100/500/30000 m ve farklı ışıklarda karşılaştır. Parallax yükleme yarıçapı ile biyom dağılımını ayır. Nissee'de kısa medyan 29 FPS olduğundan tüm dünyalara tek yoğunluk uygulama. Dorau'nun düz halka yamasını gündüz, gece, yandan ve Bis'ten incele. Tüm halka gölgelerini kapatma.

## K05 · Açılış, kapanış ve mod uyumu
KSP.log ve Player.log üzerinde gerçek hata sayısını aşama başına karşılaştır. Singularity eksik anomalileri, _BumpMap, KspiGasifier, FreeIVA Cry-2300, Astrogator ve Interstellar aboneliklerini güncel durumda tekrar kontrol et. Geçmiş uyarı güncel hata kanıtı değildir. R19 yerel DLL özetlerini CKAN güncellemesi öncesi karşılaştır. Güvenli menüden çıkış ve yeniden açılışı doğrula.

## K06 · Uzun dönem hedefleri
Yeni biyom ve canlı çeşitliliği, Bop/Laythe çarpışma ve hasar regresyonu, 100 araç tasarımının fiilî uçuş durumu, koloni ve bilim işlevleri. Küçük otlardan geçiş, büyük kaya, buz ve ağaçlarla fiziksel temas. Kerbin faunasını değiştirme. R20 bölgesel varyantlar yeni model değildir. Asteroitler ayrı araştırma konusu. DLSS 5 doğrulanmış bir entegrasyon değil. Harici grafik bileşenlerinin eski izni yalnız ayrı kopya içindi.

**Yayın beklemede.** Başarı ölçümü, kayıt bütünlüğü, geri alma ve kullanıcı onayı olmadan Samanyolu'na geçiş yok.
