# Tahtacı SMC (TSMC2)

TradingView için Pine Script v6 indikatörü. Yapı kırılımı (BOS / CHoCH), Supertrend, Bollinger orta bandı, 5dk + 15dk yön birleşmesi ve likidite seviyelerini tek bir karar motorunda toplar; grafiğe giriş, stop ve hedef planı çizer.

Altın, gümüş, Nasdaq ve DAX gibi FX/CFD enstrümanlarında gün içi (5dk / 15dk) kullanım için ayarlanmıştır.

## Güncel sürüm

**v2.8.46.** Telefondan yüklerken yorum satırları çıkarılmış [tsmc2_kisa.pine](tsmc2_kisa.pine) dosyasını yapıştır. Temel sürüm v2.8.43; her değişiklik onun üstüne yapılır ve [CHANGELOG.md](CHANGELOG.md) dosyasına yazılır.

## TradingView'a yükleme

TradingView Basic planda tek kayıtlı script hakkı olduğu için yeni sürüm ayrı script olarak kaydedilmez, mevcut TSMC2'nin üstüne yapıştırılır:

1. Bu depodaki `tsmc2.pine` dosyasını aç, **Raw** düğmesiyle ham haline geç ve tüm metni kopyala.
2. TradingView'da Pine Editör'ü aç ve kayıtlı **TSMC2** scriptini yükle.
3. Editördeki eski kodun tamamını seç, sil, yeni kodu yapıştır.
4. **Kaydet**, ardından **Grafiğe ekle** (grafikte zaten varsa kayıt sonrası kendini günceller).

Ayarların bir kısmı yeni sürümde varsayılana dönebilir; yükledikten sonra indikatör ayarlarını bir kez kontrol et.

## Sade mod (varsayılan açık)

Sade mod grafikte yalnız işe yarayan üç şeyi bırakır, arka plandaki hesaplar çalışmaya devam eder:

- **Dönüş:** BUY / SELL etiketi. Son mumlarda kırılım, 5/15 yön birleşmesi, süpürme, orta bant kıvrılması ve ST dönüşü olaylarından en az ikisi birleşince çıkar. Nedenler etikete dokununca görünür.
- **Giriş:** limit, stop, TP1 ve TP2 çizgileri. Stop en az 1 ATR; TP1 son bir günün tepesi/dibinin (likidite) 0,1 ATR önünde; TP2 fibo 1,272 ile TP1 + 1R'den yakın olanı. Orta banda ilk dokunup red gelirse BUY ✓ / SELL ✓ retest işareti.
- **Çıkış:** KAÇIŞ ve KÂR KORU uyarıları.

Volatil saatlerde (ABD veri ve spot açılış, yaz/kış saati otomatik) şerit çizilir ve yeni giriş verilmez. Plan çizgileri yalnız 1 saat ve altı grafikte çıkar; 4 saat ve günlükte grafik yalnız harita olarak kullanılır.

Sade modu kapatınca order block / FVG kutuları, ikili tepe/dip, fibo çizimleri, dış Bollinger bantları ve tahmini orta bant da görünür.

## Alarmlar

Alarm oluştururken koşul listesinde şunlar çıkar: BUY/SELL, Retest girişi, ST döndü, BB tepki, Orta bant teması, SMC plan.

Ayrıntılı mesaj (sembol, fiyat, stop) ve volatil saat başlangıcı uyarısı için koşul olarak **"Herhangi bir alert() fonksiyon çağrısı"** seçilir.
