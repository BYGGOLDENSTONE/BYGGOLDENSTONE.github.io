# Link Hub — goldenstonegames.com

Goldenstone Games'in "tüm linkler tek sayfada" sitesi. Bio'lardaki tek link alanlarına bu URL konur.

## Yapı
- `index.html` (self-contained, harici bağımlılık yok) + `avatar.jpg` (384px; orijinal `D:\UnrealProjects\marketing\brand\pp-original.png`) + `fonts\` (başlık Metamorphous, gövde Alegreya Sans — ikisi de Timberheim teması; kaynak: `D:\htmlprojects\stream-console\public\assets\fonts\`) + `icons\` (marka logoları, simple-icons SVG, fill=marka rengi gömülü; koyu zeminde X ve TikTok beyaz).
- **Public repo:** `BYGGOLDENSTONE/BYGGOLDENSTONE.github.io` — GitHub Pages, master branch kökü. Push sonrası ~1-2 dk'da canlıya geçer; kullanıcı test ederken ESKİ SÜRÜMÜ görebilir → önce deploy'u bekle, sonra **Ctrl+Shift+R** (art arda push'larda yaşandı, 2026-07-23).
- **Custom domain:** goldenstonegames.com (GoDaddy, kullanıcının; yenileme Ağu 2028; bağlandı 2026-07-23). `CNAME` dosyası repo'da; DNS = 4× A (185.199.108/109/110/111.153) + `www` CNAME → byggoldenstone.github.io; HTTPS enforced AÇIK. Eski byggoldenstone.github.io 301 ile yönlendirir (query korunur), `/t` kısa adresi de çalışır.
- **"Canlıda efekt silik görünüyor" tuzağı (2026-07-23):** kar/ateş gibi katmanlar canlıda soluk, yerel `index.html`'de belirgin görünürse sebep site DEĞİL, tarayıcı uzantısıdır — uzantılar `https://` sayfalarda çalışır ama `file://` sayfalarda varsayılan kapalıdır, asimetri buradan gelir. Doğrulama: gizli sekmede aç (uzantılar kapalı). CDP ile ölçüldü: canlı ve yerel render birebir aynı (kar pikseli 2867 vs 2351, fark yalnız animasyon karesi). Kodda büyütme/parlatma YAPMA.
- Görsel doğrulama yöntemi: Chrome headless ile `--screenshot` + `--virtual-time-budget` (runtime opacity/renk geçişleri headless'ta yarım görünür, yanıltmasın).
  - **Tuzak (2026-08-14):** headless Chrome pencereyi **en az 500px genişliğe** zorlar. `--window-size=390,900` verirsen sayfa 500px'e göre dizilip 390px'lik görüntüye kırpılır → "mobilde taşma var" sanılır, taşma YOKTUR. Mobil test için en dar 500px kullan; daha darını ölçmek gerekirse CDP `Emulation.setDeviceMetricsOverride` şart.
  - Chrome ekran görüntüsünü **asenkron** yazar: komut döndükten sonra dosya biraz gecikmeyle oluşur. Aynı komutta `Get-ChildItem` ile kontrol edersen boş görürsün. `cmd /c "chrome.exe ..."` ile çağır — "N bytes written to file" satırını basıp bekler.
- Favicon = `favicon.png` — avatar'ın dairesel kırpılmış, köşeleri şeffaf hali (avatar kare olduğu için sekmede beyaz köşe çıkarıyordu). 128×128 RGBA; **saydamlık şart** olduğu için JPEG'e çevrilemez. Avatar değişirse favicon da yeniden üretilir.
- Tüm dış linkler `target="_blank" rel="noopener"` (kullanıcı isteği).

## Sayfa ağırlığı (2026-08-14 optimizasyonu)
- **Önce 690 KB → sonra ~131 KB (%81 azalma).** Sorun tamamen iki görseldeydi: `avatar.png` 482 KB (480px, 32-bit PNG) + `favicon.png` 142 KB (256px) = transferin %92'si.
- **Avatar artık `avatar.jpg`** (384px, JPEG q88 progressive, 39 KB). JPEG güvenli çünkü kaynak görsel **tamamen opak** (alpha min=255 ile doğrulandı) — daireyi CSS'teki `border-radius:50%` kesiyor, saydamlığa gerek yok. 384px seçildi çünkü ekranda en fazla ~127px görünüyor (5.2rem × 24.5px kök), 2x/3x ekranlarda bile fazlasıyla yeter. Görünen boyutta orijinalden ortalama fark 1.79/255 → gözle ayırt edilemez.
- `og:image` / `twitter:image` de `avatar.jpg`'yi gösterir. **Bunlar hep evrensel destekli bir formatta kalsın** (WebP'ye çevirirsen bazı sosyal platform önizlemeleri bozulur).
- Fontlara `<link rel="preload" as="font" crossorigin>` eklendi. **`crossorigin` atlanamaz** — aynı origin olsa bile fontlar CORS ile çekilir, atlarsan dosya iki kez iner (preload boşa gider).
- Yeni görsel eklerken: önce "ekranda kaç px görünüyor" hesapla, kaynağı onun 2 katına indir; opaksa JPEG, saydamlık gerekiyorsa PNG.
- GitHub Pages metin dosyalarını (html/svg/css/js) otomatik gzip'liyor — `index.html` 20 KB → 5,9 KB. PNG/JPEG/woff2 zaten sıkıştırılmış, tekrar sıkıştırılmaz; onları küçültmenin tek yolu kaynağı küçültmek.
- **Ölçülmedi / bilinmiyor:** kar katmanı `background-position` animasyonu kullanıyor; bu GPU'ya devredilemez, her karede tüm ekran yeniden boyanır (iki katman). Zayıf telefonlarda takılma yapabilir. `transform: translate3d` ile yeniden yazılırsa GPU'ya geçer ama görsel birebir korunmalı. Headless Chrome'da gerçek kare süresi ölçülemedi (`--virtual-time-budget` zamanı sanallaştırıyor, 8.30ms gibi sahte-düzgün sonuç veriyor — ona güvenme).

## Düzen (2026-08-14 redesign)
- **Masaüstü:** üstte 2 blok yan yana — **Socials** (6 link, kendi içinde 2 sütun × 3 satır) | **Live Development (Turkish)** (2 link). Altında **tam genişlik ortada Timberheim vitrini**, en altta footer. "Games" ayrı bir sütun DEĞİL artık; tek oyun kaldığı için sayfanın alt-orta odağı oldu (kullanıcı isteği).
- `.columns` = `grid-template-columns: 2fr 1fr`, Socials'ın içi `.links.two-col` = `1fr 1fr`. ≤1100px'de oran `1.7fr 1fr`'e sıkışır ama Socials **iki sütun kalır**; ≤780px'de her şey tek sütun.
- Sosyal linkler ikonlu satır; **oyun kartları İKONSUZ** — sadece oyun adı kendi tema fontuyla, tipografi odaklı (kullanıcı kararı: emoji ikon YASAK). Wishlist butonuna da Steam logosu konmadı, bu kural gereği.
- **Timberheim vitrini** (`section.showcase` > `a.game.g-th`): büyük `TIMBERHEIM` başlığı (3rem) + "In development — wishlist on Steam" + `.cta` "WISHLIST NOW" hapı (turuncu, nefes alan `ctaPulse` glow'u). Kartın **tamamı** Steam sayfasına link (2026-08-14 bağlandı: appid 4674360, `data-count="/click-timberheim-steam"`). Hover'da kart turuncuya döner ve CTA dolu turuncu olur (`a.g-th:hover .cta`). Kartın altında iki uca doğru sönen mavi→turuncu gradyan çizgi. Kamp ateşi efekti tam kartın arkasına denk geliyor, bilerek.

## Çözünürlüğe göre ölçekleme (2026-08-14)
- Sayfadaki **bütün ölçüler rem**; `html { font-size }` değişince sayfa tümüyle büyür/küçülür. `.page` max-width de `80rem` (px değil) → geniş ekranda içerik de genişler.
- Kademeler hem **genişlik hem yükseklik** şartı ister; sadece genişliğe bakmak 1920×1080 gibi geniş-ama-alçak ekranlarda sayfayı kaydırmaya sokuyordu:
  | Şart | root |
  |---|---|
  | varsayılan | 16px |
  | ≥1400w & ≥800h | 17.5px |
  | ≥1800w & ≥1000h | 19px |
  | ≥2200w & ≥1200h | 22px |
  | ≥2800w & ≥1500h | 24.5px |
  | ≥781w & ≤880h | 15px |
  | ≥781w & ≤780h | 13.5px |
  | ≥781w & ≤680h | 12px |
- Alçak-ekran (max-height) kademeleri listede **sonra** gelir ki büyütme kademelerini ezebilsin. Mobilde uygulanmaz (orada kaydırma normal).
- `.page { margin-block: auto }` → uzun ekranlarda içerik dikeyde ortalanır. `align-items:center` KULLANMA: içerik ekrandan uzunsa üstten kırpar, `margin:auto` kırpmaz.
- Doğrulandı (kaydırmasız sığıyor): 2560×1300, 1920×940, 1366×700, 1100×900; 500px mobilde tek sütun düzgün.
- Yeni öğe eklerken px değil rem kullan, yoksa ölçekleme dışında kalır.

## Sayfa teması — TIMBERHEIM (2026-07-30'dan beri tek tema)
- **2026-07-30:** Steel Heaven ve Necropunk kartları sayfadan kaldırıldı, tek oyun Timberheim kaldı (kullanıcı kararı). Beraberinde silinenler: Necropunk teması (renkler, glitch/fener/scanline efektleri), Oxanium + Rajdhani fontları, `.g-sh`/`.g-np` kart stilleri, `data-set-theme` hover mekanizması ve tetiklediği JS, label/gname'lerdeki `data-text` kopyaları. Geri gelirse `bf02fdb` commit'inden alınır.
- Artık tek tema var ve `:root`'ta: buz mavisi #7cc7ff + köz turuncusu #ff9a3c, başlık Metamorphous, gövde Alegreya Sans. `data-theme` attribute'u YOK, tema değiştirme JS'i YOK. Yeni oyun/tema eklenecekse mekanizma yeniden kurulmalı.
- Timberheim kartının kendi görünümü `.g-th`; sayfa temasıyla aynı paletten ama ayrı tanımlı.
- **Efekt katmanları** (body sonunda, `pointer-events:none`, hep görünür): `#fx-snow` iki katmanlı kar (17s + 27s farklı periyot → tekrar hissi yok); `#fx-fire` alt ortada titreşen kamp ateşi ışığı (5.2s + 2.3s çift katman); `#fx-rune` sağ altta rünik taş (inline SVG çizim, rün karakteri değil — mobil tofu; dar ekranda gizli). `prefers-reduced-motion`'da animasyonlar kapalı.
- **Boyut tutarlılığı (2026-07-23):** her `@font-face`'te `size-adjust` var — fontların iç ölçüleri farklı olduğu için (Alegreya Sans %8 küçük, Metamorphous %7 büyük çizerdi) Segoe UI hedefine normalize edildi: Metamorphous 94%, Alegreya Sans 108%. Ayrıca tüm metin öğelerinde sabit sayısal `line-height` (`normal` fontun metriğinden gelip kutu boylarını oynatıyordu). **Yeni font eklerken:** fontTools ile x/cap yüksekliğini ölç, size-adjust hesapla; yeni metin öğesine mutlaka `line-height` ver.
- Tema kaynağı: `D:\htmlprojects\stream-console\public\assets\themes.css`. Rün süsleri web'de KULLANILMAZ (mobilde tofu çıkarır).

## Güncelleme akışı
1. `index.html` düzenle → commit → push. Bitti.
2. Link listesinin doğruluk kaynağı: `D:\UnrealProjects\marketing\README.md` → "Sabit linkler" tablosu. Yeni link oraya da işlenir.
3. **Bekleyen işler:**
   - **Steam sayfası yayına alınacak (kullanıcıda):** 2026-08-14 itibarıyla sayfa ONAYLI ama YAYINLANMAMIŞ — `store.steampowered.com/app/4674360/Timberheim` şu an Steam ana sayfasına yönleniyor, yani WISHLIST NOW butonu boşa gidiyor. Kullanıcı "hemen yayınlayacağım" dedi (2026-08-14) ve linkin kalmasını istedi. **Uzarsa hatırlat.** Kontrol: `Invoke-WebRequest` ile çekip `<title>`'a bak — "Welcome to Steam" geliyorsa hâlâ yayında değil.
   - Bio'lardaki linkler zamanla `goldenstonegames.com/?ref=...` yapılacak (eski github.io adresi 301 yönlendirir, acele yok; `/kanal-kontrol` ile toplu yapılabilir).
   - ~~Büyük monitörlerde sayfa küçük kalıyor~~ → 2026-08-14'te çözüldü, bkz. "Çözünürlüğe göre ölçekleme".

## Tıklama sayacı
- Her dış linkte `data-count="/click-..."` attribute'u var; tıklamalar GoatCounter'a event olarak gider (panel: goldenstonegames.goatcounter.com). Yeni link eklerken `data-count` da ekle.
- **"Yerelde sayfa 15-20 sn yükleniyor" tuzağı (2026-08-14):** GoatCounter'ın resmî örneği script'i protokolsüz verir (`src="//gc.zgo.at/count.js"`). `file://` ile açınca bu `file://gc.zgo.at/count.js` olarak çözülür, Windows adı ağ paylaşımı sanıp SMB ile aramaya kalkar ve ~20 sn timeout'a düşer. Bu sürede fontlar ve büyük ikonlar da kuyrukta bekler → sayfa yedek fontla ve eksik ikonlarla görünür, sonra birden düzelir. **Performans sorunu DEĞİL, canlı sitede de YOK.** Ölçüm: protokolsüz 21876 ms / `https://` 563 ms / script'siz 464 ms; canlı https site 654-1012 ms. Çözüm: `src` hep `https://` ile yazılır. Aynı tuzak eklenecek her üçüncü parti script için geçerli.

## Kurallar
- Sayfada oyun sloganı/rozeti YOK — stüdyo odaklı sade görünüm (kullanıcı kararı, 2026-07-15). **İstisna:** "WISHLIST NOW" butonu slogan değil, kullanıcının açıkça istediği eylem çağrısı (2026-08-14) — silme.
- `.badge` sınıfı artık yok; yerine vitrindeki `.cta` var.
- İletişim: goldenstonegames@gmail.com (footer'da, kullanıcı onayıyla kamuya açık).
