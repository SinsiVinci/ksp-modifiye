# Kanıt dizini

Yollar yerel KSP-Antigravity köküne göredir. GitHub belgelerle çalışma bağlamını taşır. Görseller ve kişisel veriler yerel kalır.

- KSP-Uc-Asama-Tam-Devir.txt, Karsilastirma/ ve Filo.csv tarihsel kaynaklar. GERI-DONUS.md eski iterasyonlar. R13/local-patches.csv, R17/ISTASYON.md, R18/R18-Notlar.md sürüme özgü notlar.
- R19/Care.cs, patched.dll, Interstellar.dll, zz_R19.cfg, scatter.tsv, first.log ve bench.txt. CKAN güncellemesi yerel yamaları ezebilir. Fark gördüğünde körlemesine geri yükleme yapma.
- R20/Rapor.md, Kesif.html, final.tsv, first.txt, bench.txt ve second.log. R20/Kayit özel yedek. final.py ve terrain.py eski önbelleğe göre üretildi, yeniden çalıştırma.
- R21/Rapor.md, Kesif.html, KSP.log, bench.txt, before.csv, metrics.csv ve zzz_R21_Dorau.cfg. R21/Lab-after geçici uçuşun arşivi. Kayıtlar sadece yerel.
- R22/Rapor.md, bench.txt, watcher.txt, stages.txt, title-fix.txt, cleanup.txt ve hash TSV'leri. R22/Kayit R19-Test yedeği, R22/Lab-repro ilk yeniden üretim kopyası, R22/Lab-after son doğrulama kopyası, R22/R22Probe.dll arşiv test eklentisi. Kayıtlar sadece yerel.

## Paylaşılan veriler
- [Paketler](veri/paketler.tsv) eski Volumetric ile devir anındaki Andromeda CKAN kimliklerinin birleşimi. Boş sürüm o listede yok anlamına gelir. Bağımlılık sütunu doğrudan isimlerdir, CKAN çözümleyicisi yerine kullanma.
- [Parça geçmişi](veri/parcalar.tsv) A/B/C anlık görüntülerinde değişim satırları. Aynı kimlik birden fazla kez geçebilir. [Filo](veri/filo.tsv) hangar ve parça sayıları.
- [Fauna](veri/fauna.tsv) R20 ek bölgesel kurallar. Ölçek değeri dünya üzerindeki ölçüm değildir.
- [Yama özetleri](veri/yerel-yamalar.tsv) Andromeda GameData içindeki seçili dosyaların devir anı SHA256 değerleri. İmza veya güvenlik garantisi değildir.
- [R21 ölçümleri](veri/R21.csv) MiB cinsinden ayrı süreç ve sistem ölçümleri. 1024 MiB = 1 GiB. Görüntü serisindeki anlık FPS değerleri yerel bench.txt ile ilişkilidir. İlk Dorau-Halka karesi yanlış açı nedeniyle galeride yer almadı.
- [R22 ölçümleri](veri/R22.csv) K01 kaynak dosya, sfs ve yedek hash farkı sayıları. Yeniden üretim, geri yükleme ve iki temiz kapanış satırları. Laboratuvar kopya başlık düzeltmesi ve ayrıntı yerel R22/Rapor.md'dedir.
- [R25 ölçümleri](veri/R25.tsv) R25 çevrimdışı denetim, hata sayıları, yama boyutları ve kayıpsız tekilleştirme metrikleri. Ayrıntı yerel R25/Rapor.md ve R25/check.py'dedir.
- [R27 dosya ölçümleri](veri/R27.tsv) ve [kurulu yama özetleri](veri/yerel-yamalar.tsv). Yerelde R27/check_all.py, R27/Rapor.md, R27/textures.tsv ve R27/interstellar.tsv.
