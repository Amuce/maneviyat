# Gece Okuması

Gece okunacak sure ve ayetler için okuma sayfası. Ana sayfada kutucuklar var: sayaçlı **Gece Okuması** listesi ve Yâsîn, Mülk, Fâtiha, İhlâs, Felak, Nâs sureleri. Üstteki **Meal** düğmesi açıkken ayete dokununca Türkçe anlamı açılır, kapalıyken açılmaz.

Arapça metin [Tanzil Projesi](https://tanzil.net)'nin "simple" metnidir ve değiştirilmeden kullanılmıştır (`sureler.js`). Türkçe anlamlar sade bir aktarımdır, resmî bir meal değildir.

## Mesajları değiştirmek

Giriş ve kapanış sayfalarındaki yazılar iki düz metin dosyasından gelir:

- `mesajlar/giris.txt`: ilk açılışta görünen mesaj
- `mesajlar/son.txt`: okuma bitince görünen mesaj

GitHub'da dosyayı aç, kalem simgesine bas, değiştir ve **Commit changes** de. Bir iki dakika içinde telefondaki sayfa da güncellenir.

Yazım kuralları:

- `# Başlık`: büyük başlık
- `> metin`: kutulu alıntı (alt alta yazılan `>` satırları aynı kutuda birleşir)
- `— Kaynak`: alıntının altındaki küçük kaynak satırı
- Arapça yazılan satırlar otomatik olarak Arapça yazı tipiyle, ortalı gösterilir
- Paragraflar arasında bir boş satır bırak

## Her gün değişen kısımlar

- `mesajlar/hadisler.txt`: giriş sayfasındaki "Bugünün hadisi" havuzu
- `mesajlar/ayetler.txt`: son sayfadaki ayet havuzu

Her girdinin arasında bir boş satır bırak; son satıra `— Kaynak` yaz. Sayfa her gün havuzdan bir tane seçer. Aynı gün içinde hep aynısı çıkar, ertesi gün başkası gelir ve havuz bitmeden hiçbiri tekrar etmez.

Mesaj dosyalarında kullanılabilecek yer tutucular:

- `{secim}`: ana sayfadaki kutucuklar (giriş mesajında nerede durmasını istiyorsan oraya, tek başına bir satıra yaz)
- `{selam}`: saate ve güne göre selam ("Hayırlı geceler", "Cuma gecen mübarek olsun" gibi)
- `{hadis}`: günün hadisi (tek başına bir satırda)
- `{ayet}`: günün ayeti (tek başına bir satırda)

## Güncelleme

`index.html` veya `sureler.js` değiştiğinde `surum.txt` içindeki sayıyı ve `index.html`'deki `SURUM` değerini birlikte bir artır. Telefondaki uygulama açılınca bu sayıya bakar; farklıysa kendini yeniler. Sadece `mesajlar/` dosyalarını değiştirdiysen buna gerek yok, onlar her açılışta zaten yeniden okunur.
