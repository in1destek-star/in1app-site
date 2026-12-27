# in1app.net — uygulamanın alan adı

Alan adı **in1app.net** 13 Aralık 2026'da alındı (Ali Emre; Cloudflare, yılda ~11 $, in1destek hesabı). Bu klasör o adreste
yayınlanan sitenin kaynağıdır; yayındaki kopya GitHub'da `in1destek-star/in1app-site` deposunda (GitHub Pages).

| Dosya | Adres | Ne |
|---|---|---|
| `download.html` | https://in1app.net/download | İndirme sayfası: telefona göre App Store ya da Play'e yönlendirir, bilgisayarda iki düğme |
| `index.html` | https://in1app.net/ | Ana sayfa: uygulama üç cümlede + iki mağaza düğmesi; yönlendirmez |
| `support.html` | https://in1app.net/support | Destek: e-posta + abonelik iptali · hesap silme · telefon değiştirme + en altta işletenin adı ve adresi (gizlilik metninin 1. bölümüyle aynı) |
| `connect.html` | https://in1app.net/connect | Kendi YZ'ni bağla — onay sayfası (kodu gösterir, onayı bekler). Hiçbir yerden bağlantı verilmez; adresi `giris.ts` › `ONAY_SAYFASI` ile birlikte değişir |
| `docs.html` | https://in1app.net/docs | Bağlantının belge sayfası (Claude ve ChatGPT dizin başvurusu ister): ne yapar, nasıl bağlanır, araçlar, veriler. Ana sayfadan bağlantı verilmez; adresi `giris.ts` › `BELGE_SAYFASI` |
| `favicon.ico` · `icon-512.png` · `apple-touch-icon.png` | — | Sitenin simgesi (27 Aralık 2026): Claude dizini logoyu ana alan adının favicon'undan okuyor — yokken başvuru "logo bulunamadı" diye geri döndü. Kaynak `supabase/dizin/chatgpt-paketi/assets/logo.png` |
| `CNAME` | — | GitHub Pages'e alan adını söyler; silinirse site alan adından düşer |

**Yükleme:** GitHub'da depo › Add file › Upload files (Chrome'da in1destek oturumu; Mac'teki gh hesabının yetkisi yok).

**Alan adı kayıtları (Cloudflare › in1app.net › DNS):** kök için GitHub Pages'in dört A kaydı (185.199.108–111.153), `www` için
bir A kaydı (185.199.108.153; GitHub köke yönlendirir) — hepsi "DNS only" (gri bulut), yoksa GitHub sertifika alamaz.

Gizlilik sitesi bu depoya taşınmadı, KENDİ ALT ALAN ADINDA: `legal.in1app.net` (14 Aralık 2026) — kaynak `projectc/gizlilik/`,
yayını `in1destek-star/in1-gizlilik` deposu (Pages, özel alan adı). DNS'te `legal` CNAME → `in1destek-star.github.io` ("DNS only");
`_github-pages-challenge-in1destek-star` TXT kaydı alan adının GitHub hesabında doğrulanmasıdır, silinmez.
