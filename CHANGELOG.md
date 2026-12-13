# Sürüm geçmişi

Yeniden eskiye. Her sürüm bir öncekinin üstüne yapılır.

## v2.8.47

- Bozulan bölge etiketi "bozuldu (L)/(S)" yerine "long iptal ↓" / "short iptal ↑".

## v2.8.46

- "bozuldu (L)" / "bozuldu (S)" artık kutunun içinde değil: kutunun dışında, oku kutunun kenarını gösteren gri etiket (long bölgede alt kenarın altında, short bölgede üst kenarın üstünde). Bozulan kutunun içi boş kalır; etiket kutuyla birlikte silinir.

## v2.8.45

- Bozulan giriş bölgesi yazısı yönüyle: "bozuldu (L)" / "bozuldu (S)", kutunun sol altına yaslı.
- CHoCH etiketinde yön: "CHoCH ↑ (L)" / "CHoCH ↓ (S)".
- Kısa sürüm eklendi: tsmc2_kisa.pine, yorum satırları çıkarılmış hali (~96 bin karakter). Telefonda yapıştırma ~100 bin karakterde kesildiği için telefondan bunu yapıştır. Kod tam sürümle aynı.

## v2.8.44 — SMC yapı · süpürme

- İç yapı BOS / CHoCH etiketleri geri geldi (3 mumluk pivot, kapanışla onaylı, sade modda da görünür; grafikte son 4 tanesi kalır). Açıkken eski 8 mumluk yapı etiketleri çizilmez.
- Süpürme → kırılım → giriş bölgesi: dip/tepe fitille süpürülüp kapanış geri dönünce "süpürme" işareti; ardından iç yapı kapanışla kırılırsa kırılımdan önceki taban giriş bölgesi kutusu olur. Kapanış bölgenin ötesine geçerse kutu griye döner. Süpürme kırılıma dönüşmezse işareti silinir.
- Denge %50 çizgisi (üstü pahalı, altı ucuz), varsayılan kapalı.
- Yeni alarmlar: BOS / CHoCH, SMC süpürme, SMC giriş bölgesi, SMC bölgeye dönüş; isteğe bağlı tek alarma ekleme.
- Üst periyot filtresi yok. Bu bir işaretleme aracıdır, geçmiş testte kendi başına kazanç göstermedi.

## v2.8.43 — temel sürüm (sade)

Bundan sonraki geliştirmelerin başlangıç noktası.

- TP1, likidite seviyesinin 0,1 ATR önüne konur (seviye dolmadan dönüşte kaçmasın).
- TP2: fibo 1,272 ile TP1 + 1R'den yakın olanı; fibo yoksa TP1 + 1R.
- Fibo 1,618 hedef olarak kullanılmaz.

## v2.8.42

- TP1 likiditesi son bir günün tepesi/dibi (15dk'da ≈96, 5dk'da ≈288 mum; en çok 300).
- TP2: aynı yönde fibo 1,272 (TP1'in ötesindeyse), yoksa TP1 + 1R ya da bant.

## v2.8.41

- Stop en az 1 ATR.
- TP1 son 30 mumun tepesi/dibi, en az 1R en çok 3R.
- TP2: TP1 + 1R ya da karşı bant, hangisi uzaksa.

## v2.8.40

- Volatil saatte BUY/SELL çizilmez; şartlar sürüyorsa şerit bitince ilk mumda çıkar.

## v2.8.39

- Volatil saatte soluk BUY/SELL.
- Retest girişi volatil saatte çıkmaz.

## v2.8.38

- Küçük BUY / SELL etiketleri.
- Olaylara grafik Supertrend dönüşü eklendi; kıvrılma = orta bant eğiminin işaret değiştirmesi.
- Retest işareti: BUY/SELL sonrası orta banda ilk dokunup red gelirse BUY ✓ / SELL ✓ ve alarm.
- 15dk ters ise açıklamada küçük lot uyarısı.

## v2.8.37

- DÖNÜŞ etiketi tek satır ve küçük; nedenler dokununca görünür.
- TP2 en az 2R.
- Sade modda biten ikili hedef yazıları silinir.

## v2.8.36

- Kıvrılma şartı sıkılaştı: short limit için orta bant düz/aşağı, long için düz/yukarı.
- DÖNÜŞ etiketinde "retest bekle" / "geri çekilme bekle" (kırılım mumunda kovalanmaz).

## v2.8.35

- "Şimdi al" kaldırıldı; fiyat orta bandın ters tarafındaysa plan yok, "bekle" yazısı.
- 5dk/15dk ters iken plan çizgisi yok.
- Kaçış: son 10 mumun dibi/tepesi; orta bant/ST yalnız daha yakınsa.

## v2.8.34

- DÖNÜŞ kuralı: kırılım ön şart değil. Son N mumda dört olaydan (kırılım, 5/15 yön birleşmesi, süpürme, orta bant kıvrılması) en az ikisi ve mum orta bandın doğru tarafında.
- Etikette nedenler.

## v2.8.33

- **Sade mod** eklendi (varsayılan açık): yalnız dönüş, giriş, çıkış görünür; diğer katmanlar gizli, hesaplar çalışır.
- Birleşik DÖNÜŞ ↑/↓ (yön başına bir kez, alarm).
- Kısa plan yazıları; TEPKİ yerine KÂR KORU.

## v2.8.32

- Plan/dolum, volatil şerit ve dünkü tepe/dip yalnız 1 saat ve altı grafikte.
- İşlem yokken negatif yüzde gösterilmez.
- İkili yazıları küçüldü; lot < 0,01 uyarısı.

## v2.8.31

- Toplu denetim sürümü: yön 5dk + 15dk ile belirlenir, 1s/4s yalnız hedef/çıkış için.
- Orta bant kıvrılmadan ters limit yok.
- TREND planı kapalı, TEPKİ çıkış uyarısı (ayardan açılır).
- Süpürme/erken giriş yalnız ST yönünde.
- Fibo: dönüşte tüm bacak, devamda son geri çekilme; 0,382 · 0,705 · sığ bölge.
- Lot hesabı, dünkü tepe/dip süpürmesi, 3 satırlık panel, biten planlara kapanış etiketi, gerçek R.

## v2.8.30

- Geçmiş fiboların altın bölgesi soluk kalır.
- Yazı kaydırma en çok 2 adım.

## v2.8.29

- Fibo başlangıç/bitiş noktaları grafikte ve panelde.
- Sağ kenar yazı aralığı genişledi.

## v2.8.28

- Fibo itkisi son ters kırılımdan bu yana en dip/tepe.
- Sağ kenar yazıları birbiriyle çakışmaz.

## v2.8.27

- İkili tepe/dip arası en az 12 mum.
- Süpürme girişi (giriş + stop, alarm); ikili onayda erken giriş stopu.
- R yazısı gerçek riskten; orta bant eğimi panelde.

## v2.8.26

- Fibo yalnız büyük itkide (3 ATR); fibo yazıları sağ kenarda.

## v2.8.25

- Otomatik fibo (yalnız görsel): altın bölge 0,618–0,786, 0,5, uzantılar 1,272 / 1,618.

## v2.8.24

- Pozisyon açıkken panel pozisyon durumunu yazar.

## v2.8.23

- Sadeleşme: çift üçgenler kaldırıldı, bazı işaretler varsayılan kapalı, kutu ve bantlar daha saydam.

## v2.8.22

- Bağımsız inceleme düzeltmeleri: dolum fitille, volatil saatte limit iptali, ikili formasyon düzeltmeleri, sınırlı sinyal etiketleri.

## v2.8.21

- İkili onay yazısı ve hedef çizgisi; hedefe ulaşınca ✓.

## v2.8.20

- İkili klasik mod varsayılan; onayda ölçülen hedef.

## v2.8.19

- Üçüncü tepe/dip = ÜÇLÜ; klasik mod seçeneği.

## v2.8.18

- Bozulan ikili formasyon silinir; en az 1 ATR derinlik.

## v2.8.17

- İkili tepe/dip için ayrı, kısa pivot (4 mum); tolerans 0,2 ATR.

## v2.8.16

- İkili tepe / dip (likidite havuzu), süpürme ve boyun kırılımı işareti, alarm.

## v2.8.15

- Son 3000 mumda hesap; kıyas kapalıysa BTC yüklenmez; panel sol altta.

## v2.8.14

- Tahmini orta bant; canlı bölge testi.

## v2.8.13

- Volatil saat 15 dk önce başlar ve alarm verir.

## v2.8.12

- Kısa güç yazısı; yakın bölge yazıları aralanır.

## v2.8.11 ve öncesi

Kayıtlı ilk sürüm. Temel yapı:

- Tek karar motoru ve sürekli skor; Supertrend katmanı.
- Bölge filtreli kilitli TREND planı ve Bollinger TEPKİ planı.
- Order block / FVG bölgeleri ve bölge güç puanı.
- Volatil saat şeridi (ABD veri + açılış, yaz/kış saati otomatik).
- Dolum takibi, KAÇIŞ yönergesi, mini panel, Türkçe etiketler.
- Üst periyot yönü ve repaint düzeltmesi; enstrümana göre RS filtresi.
