# Hotel Dusk: Room 215 Türkçe Yama

Nintendo DS oyunu **Hotel Dusk: Room 215** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

![Oyun içinden ekranlar: başlık, Rosa ile konuşma, süit seçimi, Dunning, kayıt kartı, otel haritası](ekranlar.png)

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Hotel Dusk: Room 215 (USA) |
| Oyun kodu | AWIE |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `13ea81eb59c1707373cc0211702caaa7d6dbe78b` |

Yama **yalnızca bu sürümde** çalışır. Avrupa baskısı ya da önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `f87addf057d26b4e3afeddfa149d505399bd5d9e`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (program kurmadan)
1. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) sayfasını açın.
2. **ROM file:** `Hotel Dusk - Room 215 (USA).nds`
3. **Patch file:** `Hotel Dusk TR v1.0.xdelta`
4. **Apply patch** düğmesine basın ve çıkan dosyayı kaydedin.

İşlem tamamen tarayıcınızda yapılır, dosyanız hiçbir sunucuya yüklenmez.

### Windows
[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile: *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. İşlemden önce ROM'unuzun bir yedeğini alın.

### Android
UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.

### Linux / macOS
```
xdelta3 -d -s "Hotel Dusk - Room 215 (USA).nds" "Hotel Dusk TR v1.0.xdelta" "Hotel Dusk (TR).nds"
```

## Oynarken

Oyun kitap gibi, DS yan tutularak oynanır. Emülatörde ekranı 90 derece döndürün (melonDS: *View > Screen rotation*).

## Neler çevrildi

- On bölümün bütün konuşmaları, Kyle'ın iç sesi, soru menüleri, bölüm sonu soruları ve bölüm özetleri
- Not defteri: eşyalar, kişi notları, notlar, menüler, kayıt ekranı
- Eşya adları ve açıklamaları, oda ve yer adları, harita etiketleri, kat planları
- Yazılı resimler: açılış altyazıları, bölüm başlıkları, el seçimi ve başlık menüsü, düğmeler, eşya etiketleri, oda plakaları, Game Over menüsü
- Bulmaca ve yakın çekimlerdeki yazılar: kayıt kartı, yapboz, kalem kazıması, sigorta paneli, kaset düğmeleri, televizyon, şifre çözücü, otomat
- Mila'nın el yazısı notları
- Saatler 24 saat biçiminde (17:00), tarihler Türkçe (28 Aralık 1979)
- Fonta Türkçe harfler eklendi: Ğ ğ İ ı Ş ş (Ç Ö Ü fontta zaten vardı)

## Bilinen eksikler

- Şifre makinesindeki iki satır ("A MEMENTO IN / A ROOM OF LOVE") İngilizce bırakıldı: şifre makineye İngiliz harfleriyle giriliyor.
- Hotel Dusk logosu, karakter ad plakaları, "GAME OVER" yazısı, NougaChew! ve diğer ürün ambalajları, şarap etiketi ve bulmaca cevabı olan harfler (JENNY gibi) bilerek değiştirilmedi.
- Fontta Â yok, şapkalı kelimeler şapkasız yazıldı.

## Kayıt dosyası

Yamalı oyun kendi kaydını oluşturur. İngilizce sürümdeki bir kaydı kullanmak isterseniz `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Hotel Dusk (TR).sav`). Bu yol denenmedi; önce kaydınızın yedeğini alın.

## Test

melonDS ile test edildi: el seçimi, başlık, açılış, birinci bölümün başı (lobi, Rosa, zil, Dunning, süit seçimi, kayıt kartı, oda anahtarı), soru ekranı, yürüme haritası, not defteri, kaydetme ve yükleme. Gerçek bir DSi'de (flaş kart) de denendi; orada görülen iki hata (siyah harita ve bavulda donma) düzeltildi. Metnin tamamı çevirmenlerden ayrı bir okumadan geçti. Sonraki bölümler oyun içinde henüz baştan sona oynanmadı; bu bölümlerden gelecek bildirimler özellikle değerli.

## Hata bildirimi

Yazım hatası, taşan satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun hangi bölümünde, hangi ekranında olduğunu belirterek yazın.

## Sürüm notları

- **v1.0**: ilk sürüm

---

Bu ticari olmayan bir hayran çevirisidir. Hotel Dusk: Room 215 Nintendo ve CING'e aittir. Yama ve ROM satılamaz.
