# Link Hub — goldenstonegames.com

Goldenstone Games'in "tüm linkler tek sayfada" sitesi. Bio'lardaki tek link alanlarına bu URL konur.

## Yapı
- `index.html` (self-contained; tek harici istek GoatCounter script'i) + `fonts/montserrat-latin.woff2` + `icons/` (5 simple-icons SVG, hepsi düz beyaz `fill="#FFFFFF"`) + `snipsnipsheep.jpg` (oyun kartı) + `favicon.png` + `og.jpg` (link önizlemesi).
- `t/index.html`: TikTok kısa adresi, `/?ref=tiktok`'a yönlendirir. `CNAME` = goldenstonegames.com.
- **Public repo:** `BYGGOLDENSTONE/BYGGOLDENSTONE.github.io` — GitHub Pages, master branch kökü. Push sonrası ~1-2 dk'da canlıya geçer; kullanıcı test ederken ESKİ SÜRÜMÜ görebilir → önce deploy'u bekle, sonra **Ctrl+Shift+R** (art arda push'larda yaşandı, 2026-07-23).
- **Custom domain:** goldenstonegames.com (GoDaddy, kullanıcının; yenileme Ağu 2028; bağlandı 2026-07-23). DNS = 4× A (185.199.108/109/110/111.153) + `www` CNAME → byggoldenstone.github.io; HTTPS enforced AÇIK. Eski byggoldenstone.github.io 301 ile yönlendirir (query korunur), `/t` kısa adresi de çalışır.
- `_review/` (git-ignore'da): tasarım onayı için ekran görüntüleri ve notlar. Yayına gitmez.
- Tüm dış linkler `target="_blank" rel="noopener"` (kullanıcı isteği).

## Marka (2026-12-03 redesign)
- Kaynak: `D:\unityhub\_Studio\Brand\Logo\final\` (README orada). İşaret = kalın "GG" (Zilla Slab Bold, path), wordmark = GOLDENSTONE + altında çizgili küçük GAMES (Montserrat ExtraBold/SemiBold).
- **Beyaz #FFFFFF, zemin #0F0F10.** Gradyan, doku, parıltı, animasyon, altın YOK. Sadece hover geçişleri (≤150 ms); `prefers-reduced-motion`'da geçişler de kapalı.
- Diğer renkler: soluk metin `#9A9AA2`, ince çizgiler/kenarlar `#2A2A2E`, hover zemini `rgba(255,255,255,.06)`.
- Başlık = `svg/lockup_stacked_white.svg` **inline** (h1 içinde, `role="img"` + `aria-label`). Logo değişirse SVG'yi yeniden yapıştır.
- Gövde fontu Montserrat: `final/fonts/Montserrat[wght].ttf`'ten fontTools ile üretildi — değişken font, ağırlık ekseni **500-800'e kısıtlı** (instancer), temel latin + birkaç noktalama (©, –, —, ’, “ ”, …, ·) alt kümesi, woff2, 24 KB. Yeni karakter gerekirse yeniden üret, yoksa o karakter yedek fontla çizilir.
- Favicon = koyu (#0F0F10) daire içinde beyaz GG, köşeler şeffaf, 128×128 RGBA PNG (`png/mark_white.png`'den, mark genişliği dairenin %70'i). **Saydamlık şart** olduğu için JPEG'e çevrilemez.
- `og:image` / `twitter:image` = `og.jpg`, 1200×630, #0F0F10 üstünde ortalanmış dikey lockup (yükseklik 300px). `twitter:card` = `summary_large_image`. **Bu görseller hep evrensel formatta kalsın** (WebP'ye çevirme, bazı platform önizlemeleri bozulur).
- Metin dili: stüdyo tek kişi; bir cümle stüdyo adına konuşursa "we" değil **"I"**. Metin zaten minimum.

## Düzen
- Tek ortalı sütun (`.page` max-width `34.5rem`): logo → **SOCIALS** etiketi → sosyal grid → **GAMES** etiketi → oyun kartı → footer.
- Bölüm etiketleri logodaki çizgili GAMES satırının yankısı: küçük, aralıklı büyük harf, iki yanda 1px `#2A2A2E` çizgi.
- **Socials** (bu sırayla): YouTube, TikTok, Instagram, Reddit, Discord. 2 sütun grid; Discord tam genişlik (`a.wide`, sağda soluk "Join the server"). İkon + isim satırları, 1px `#2A2A2E` kenar; hover = beyaz kenar + hafif beyaz zemin.
- **Oyun kartı** (`a.game`, kartın TAMAMI Steam linki): Snip Snip Sheep, `snipsnipsheep.jpg` (Steam header kapsülü 920×430, kaynak `D:\unityhub\SheepShearing\Docs\Launch\Store\1_store_assets\header_920x430.png`, JPEG q84 progressive, 49 KB) + başlık + "A cozy sheep-shearing incremental for PC." + "WISHLIST ON STEAM" hapı (beyaz çerçeve; kart hover'ında beyaz dolar, glow/pulse YOK). Emoji ikon YASAK, Steam logosu da yok.
- Footer: iletişim goldenstonegames@gmail.com (kullanıcı onayıyla kamuya açık) + "© 2026 Goldenstone Games".
- ≤600px: sosyal grid tek sütun, kartın alt kısmında CTA başlığın altına iner.

## Linkler (2026-12-03 kullanıcı kararı)
| Link | URL | data-count |
|---|---|---|
| YouTube | https://www.youtube.com/@goldenstonegames | /click-youtube |
| TikTok | https://www.tiktok.com/@goldenstonegamess | /click-tiktok |
| Instagram | https://www.instagram.com/goldenstonegamess/ | /click-instagram |
| Reddit | https://www.reddit.com/user/goldenstonegames/ | /click-reddit |
| Discord (yeni sunucu) | https://discord.gg/j9q5NH8sXW | /click-discord |
| Snip Snip Sheep (Steam) | https://store.steampowered.com/app/5703780/ | /click-snipsnipsheep-steam |
| E-posta | mailto:goldenstonegames@gmail.com | /click-email |

- **Kaldırılanlar (2026-12-03):** X, Bluesky, Kick, kişisel YouTube (@burakaltintas0), "Live Development (Turkish)" bloğu, eski Discord daveti, Timberheim (kart, tema, Steam linki), avatar.jpg, Metamorphous + Alegreya Sans fontları, kar/ateş/rün efektleri. **Eski Timberheim teması git geçmişinde: commit `7a1ffc8`** (ondan önceki Steel Heaven/Necropunk temaları `bf02fdb`'de).
- Link listesinin doğruluk kaynağı: `D:\UnrealProjects\marketing\README.md` → "Sabit linkler" tablosu. Yeni link oraya da işlenir.

## Çözünürlüğe göre ölçekleme
- Sayfadaki **bütün ölçüler rem**; `html { font-size }` değişince sayfa tümüyle büyür/küçülür. Yeni öğe eklerken px değil rem kullan.
- Sayfanın toplam yüksekliği ≈ **55 rem** (padding dahil). Kademeler bunu ekrana sığdıracak şekilde hem **genişlik hem yükseklik** şartı ister (sadece genişlik 1920×1080 gibi geniş-ama-alçak ekranda kaydırma açar):
  | Şart | root | sayfa ≈ |
  |---|---|---|
  | varsayılan | 16px | 872px |
  | ≥1400w & ≥960h | 17px | 927px |
  | ≥1800w & ≥1060h | 18.5px | 1008px |
  | ≥2200w & ≥1250h | 22px | 1199px |
  | ≥2800w & ≥1500h | 25px | 1363px |
  | ≥781w & ≤920h | 15px | 818px |
  | ≥781w & ≤840h | 13.5px | 736px |
  | ≥781w & ≤760h | 12px | 654px |
  | ≥781w & ≤650h | 11px | 601px |
- Alçak-ekran (max-height) kademeleri listede **sonra** gelir ki büyütmeleri ezebilsin. Mobilde (≤780w) uygulanmaz, orada kaydırma normal. Sayfaya yükseklik eklersen tablodaki sınırları yeniden hesapla (root ≤ görünür yükseklik / 55).
- `.page { margin-block: auto }` → uzun ekranlarda içerik dikeyde ortalanır. `align-items:center` KULLANMA: içerik ekrandan uzunsa üstten kırpar.
- Doğrulandı 2026-12-03 (kaydırmasız): görünür alan 1904×985, 1904×845, 2544×1345, 2544×1205, 1350×673, 1424×705, 1584×805, 1264×625; 500px mobilde temiz tek sütun.

## Sayfa ağırlığı (2026-12-03)
- **~91 KB transfer** (gzip'li html/svg dahil): index.html 17 KB → 6.8 KB gzip, font 24 KB, oyun görseli 49 KB, favicon 8.5 KB, 5 ikon ~3 KB. + GoatCounter count.js (~3.5 KB, harici). `og.jpg` (29 KB) sadece link önizlemelerinde iner. (Eski Timberheim sayfası ~131 KB idi; ondan önce 690 KB.)
- Font `<link rel="preload" as="font" crossorigin>` ile önden iner. **`crossorigin` atlanamaz** — aynı origin olsa bile fontlar CORS ile çekilir, atlarsan dosya iki kez iner.
- Yeni görsel eklerken: önce "ekranda kaç px görünüyor" hesapla, kaynağı onun ~2 katına indir; opaksa JPEG, saydamlık gerekiyorsa PNG. Oyun görseli ekranda 34.5rem ≈ 414-860px görünüyor; kaynak 920px (Steam header'ın tam boyu, daha büyüğü yok).
- GitHub Pages metin dosyalarını (html/svg/css/js) otomatik gzip'liyor. PNG/JPEG/woff2 zaten sıkıştırılmış; onları küçültmenin tek yolu kaynağı küçültmek.

## Görsel doğrulama
- Chrome headless ile `--screenshot` + `--virtual-time-budget`.
  - **Tuzak (2026-08-14):** headless Chrome pencereyi **en az 500px genişliğe** zorlar. `--window-size=390,900` verirsen sayfa 500px'e göre dizilip kırpılır → "mobilde taşma var" sanılır, taşma YOKTUR. Mobil test için en dar 500px; daha darı için CDP `Emulation.setDeviceMetricsOverride` şart.
  - Chrome ekran görüntüsünü **asenkron** yazar: komut döndükten sonra dosya gecikmeyle oluşur. `cmd /c "chrome.exe ..."` ile çağır — "N bytes written to file" satırını basıp bekler.
  - `--headless=new` + `--dump-dom` modunda `innerHeight` = pencere yüksekliği − ~95px (ölçüm için kullanışlı: 1920×1080 pencere ≈ gerçek tarayıcıdaki 1920×985 görünür alan). `--screenshot` ise pencerenin tamamını görünür alan sayar.
  - Yükseklik ölçümü: sayfanın geçici kopyasına `document.documentElement.scrollHeight`'ı body attribute'una yazan küçük script ekle, `--dump-dom` ile oku, kopyayı sil.
- **"Canlıda farklı görünüyor" tuzağı (2026-07-23):** canlı `https://` sayfa yerel `file://` kopyadan farklı görünürse sebep genelde tarayıcı uzantısıdır (uzantılar `file://`'da varsayılan kapalı). Gizli sekmede kontrol et.

## Tıklama sayacı
- Her dış linkte `data-count="/click-..."` attribute'u var; tıklamalar GoatCounter'a event olarak gider (panel: goldenstonegames.goatcounter.com). Yeni link eklerken `data-count` da ekle.
- **"Yerelde sayfa 15-20 sn yükleniyor" tuzağı (2026-08-14):** GoatCounter'ın resmî örneği script'i protokolsüz verir (`src="//gc.zgo.at/count.js"`). `file://` ile açınca bu `file://gc.zgo.at/count.js` olarak çözülür, Windows adı ağ paylaşımı sanıp SMB ile arar ve ~20 sn timeout'a düşer. Canlı sitede YOK. Ölçüm: protokolsüz 21876 ms / `https://` 563 ms. Çözüm: `src` hep `https://` ile yazılır. Aynı tuzak eklenecek her üçüncü parti script için geçerli.

## Güncelleme akışı
1. `index.html` düzenle → commit → push. Bitti.
2. Bekleyen: bio'lardaki linkler zamanla `goldenstonegames.com/?ref=...` yapılacak (eski github.io adresi 301 yönlendirir, acele yok; `/kanal-kontrol` ile toplu yapılabilir).

## Kurallar
- Sayfada slogan/rozet YOK — stüdyo odaklı sade görünüm (kullanıcı kararı, 2026-07-15). **İstisna:** "WISHLIST ON STEAM" butonu, kullanıcının açıkça istediği eylem çağrısı — silme. Oyunun tek satırlık açıklaması da kullanıcı onaylı (2026-12-03).
- Emoji ikon yok; ikonlar düz beyaz, marka renkli ikon yok.
