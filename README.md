# Hotel Dusk: Room 215 Türkçe Yama

Nintendo DS oyunu **Hotel Dusk: Room 215** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v1.0, 10.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![Hotel Dusk: Türkçe kayıt kartı](img/ekran-1.webp) | ![Hotel Dusk: hizmetçiyle Türkçe konuşma](img/ekran-2.webp) |
| ![Hotel Dusk: Türkçe soru seçenekleri](img/ekran-3.webp) | ![Hotel Dusk: Kyle: Odaya numara yeter. O kadar.](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Hotel Dusk: Room 215 (USA) |
| Oyun kodu | AWIE |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `13ea81eb59c1707373cc0211702caaa7d6dbe78b` |

Yama **yalnızca bu sürümde** çalışır. Avrupa baskısı ya da önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `f87addf057d26b4e3afeddfa149d505399bd5d9e`

**Oynarken:** Oyun kitap gibi, DS yan tutularak oynanır. Emülatörde ekranı 90 derece döndürün (melonDS: *View > Screen rotation*).

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/hotel-dusk/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Hotel Dusk - Room 215 (USA).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Hotel Dusk (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Hotel Dusk - Room 215 (USA).nds" "Hotel Dusk TR v1.0.xdelta" "Hotel Dusk (TR).nds"
```

## Neler çevrildi

- On bölümün bütün konuşmaları, Kyle'ın iç sesi, soru menüleri, bölüm sonu soruları ve bölüm özetleri
- Not defteri: eşyalar, kişi notları, notlar, menüler, kayıt ekranı
- Eşya adları ve açıklamaları, oda ve yer adları, harita etiketleri, kat planları
- Yazılı resimler: açılış altyazıları, bölüm başlıkları, el seçimi ve başlık menüsü, düğmeler, eşya etiketleri, oda plakaları, Game Over menüsü
- Bulmaca ve yakın çekimlerdeki yazılar: kayıt kartı, yapboz, kalem kazıması, sigorta paneli, kaset düğmeleri, televizyon, şifre çözücü, otomat
- Mila'nın el yazısı notları
- Saatler 24 saat biçiminde (17:00), tarihler Türkçe (28 Aralık 1979)
- Fonta Türkçe harfler eklendi: Ğ ğ İ ı Ş ş (Ç Ö Ü fontta zaten vardı)

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi |
| DeSmuME | denenmedi |
| Flaş kart | denendi, DSi'de bir kez |
| DSi | denendi, bir kez (flaş kartla); ayrıca gerçek DSi, TWiLight Menu++ ile SD karttan: denendi, çalışıyor (kısa süre, 15-20 dk; sorun görülmedi) |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Şifre makinesindeki iki satır ("A MEMENTO IN / A ROOM OF LOVE") İngilizce bırakıldı: şifre makineye İngiliz harfleriyle giriliyor.
- Hotel Dusk logosu, karakter ad plakaları, "GAME OVER" yazısı, NougaChew! ve diğer ürün ambalajları, şarap etiketi ve bulmaca cevabı olan harfler (JENNY gibi) bilerek değiştirilmedi.
- Fontta Â yok, şapkalı kelimeler şapkasız yazıldı.

## Test

melonDS ile test edildi: el seçimi, başlık, açılış, birinci bölümün başı (lobi, Rosa, zil, Dunning, süit seçimi, kayıt kartı, oda anahtarı), soru ekranı, yürüme haritası, not defteri, kaydetme ve yükleme.

Gerçek bir DSi'de (flaş kart) de denendi; orada görülen iki hata (siyah harita ve bavulda donma) düzeltildi. Gerçek DSi, TWiLight Menu++ ile SD karttan da denendi: çalışıyor (kısa süre, 15-20 dk; sorun görülmedi). Metnin tamamı çevirmenlerden ayrı bir okumadan geçti.

Oyun içinde henüz görülmeyenler: sonraki bölümler baştan sona oynanmadı. 3DS'te denenmedi. Bu bölümlerden gelen bildirimler özellikle değerli.

## Kayıt dosyası

Yamalı oyun kendi kaydını oluşturur. İngilizce sürümdeki bir kaydı kullanmak isterseniz `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Hotel Dusk (TR).sav`). Bu yol denenmedi; önce kaydınızın yedeğini alın.

Emülatör kayıt anları (save state) kullanmayın; oyunun kendi kaydını kullanın.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun hangi bölümünde, hangi ekranında olduğunu belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0** (10.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Hotel Dusk: Room 215 Nintendo ve CING'e aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.0 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.0 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
