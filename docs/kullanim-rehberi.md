# OpenBoard kullanım rehberi

Bu rehber OpenBoard v0.7.0 sürümüne göredir.

Yönetim ekranındaki her özelliği adım adım anlatır. Görüntüler örnek okulun (Erdem Bayazıt Anadolu Lisesi) panosundan alındı; içerikler ve duyurular örnektir. Kendi panonda içerikler farklı olur, düğmeler ve sayfalar aynıdır.

## İçindekiler

1. [Yönetime giriş](#1-yönetime-giriş)
2. [Ana sayfa](#2-ana-sayfa)
3. [Duyuru ekleme](#3-duyuru-ekleme)
4. [Fotoğraf, video, YouTube ve sunu ekleme](#4-fotoğraf-video-youtube-ve-sunu-ekleme)
5. [İçerikler](#5-i̇çerikler)
6. [Düzen](#6-düzen)
7. [Ek kutular](#7-ek-kutular)
8. [Kayan yazı](#8-kayan-yazı)
9. [Takvim](#9-takvim)
10. [Turnuvalar](#10-turnuvalar)
11. [Turnuva Masası](#11-turnuva-masası)
12. [Müzik](#12-müzik)
13. [Acil duyuru](#13-acil-duyuru)
14. [Ayarlar](#14-ayarlar)
15. [Geçmiş ve geri alma](#15-geçmiş-ve-geri-alma)
16. [Telefonda kullanım](#16-telefonda-kullanım)

Pano, tahtada tam ekran görünen sayfadır:

![Tahtada görünen pano: üstte saat ve hava durumu, ortada dönen duyuru, sağda okul haberleri, altta hava grafiği, turnuva ve kayan yazı](rehber/pano.png)

Yönetim ekranı panoyu hazırladığın yerdir. Sol menüde **Ana sayfa**, **İçerikler**, **Turnuvalar**, **Müzik**, **Düzen**, **Ayarlar** ve **Hakkında** vardır. **Ekle** düğmesi ve **Acil duyuru** her sayfada hazır durur.

Birçok ekranda ayrıntılar kapalı gelir. Başlığın yanındaki üçgene basınca açılır. Değiştirdiğin her şey sayfanın altındaki tek **Kaydet** düğmesiyle kaydedilir.

---

## 1. Yönetime giriş

Yönetim ekranı, tahtadaki OpenBoard'a aynı okul ağındaki telefon veya bilgisayardan girmeni sağlar.

1. Tahta bilgisayarında OpenBoard penceresini aç. Pencerede yönetim adresi ve karekod yazar.
2. Telefonundan karekodu okut ya da adresi tarayıcıya yaz. Adres `/yonetim` ile biter.
3. **Şifre** alanına yönetim şifreni yaz, **Giriş yap**'a bas.
4. İlk kurulumda şifreyi sen belirlersin: en az 8 karakter yaz, **Şifre (tekrar)** alanına aynısını gir, **Şifreyi kaydet**'e bas.

![Giriş ekranı: okul logosu, Şifre alanı ve Giriş yap düğmesi](rehber/giris.png)

**Şifremi unuttum:** Tahta bilgisayarında OpenBoard penceresini aç ve **Şifreyi sıfırla** düğmesini kullan. Şifreni sonradan değiştirmek için [Ayarlar](#14-ayarlar) içindeki **Güvenlik ve yedek** grubuna bak.

> İpucu: Adresi telefonunun ana ekranına kısayol olarak ekle, her seferinde karekod okutmana gerek kalmaz.

## 2. Ana sayfa

Ana sayfa günlük işlerin başlangıç noktasıdır.

1. Soldaki menüden **Ana sayfa**'yı aç.
2. **Pano şu an** kutusu panonun bağlı olup olmadığını, son bilgi saatini, kaç içeriğin yayında olduğunu ve dönen içeriklerin sırasını gösterir. Pano bağlı değilse burada "Pano bağlantısı yok" yazar.
3. **Duyurular** listesinde yayındaki ve taslak duyuruları görürsün. Kalem simgesi duyuruyu düzenlemeye açar.
4. Sağ üstteki **Duyuru ekle** yeni duyuru formunu açar.
5. Listenin altındaki **Tüm içerikler** seni [İçerikler](#5-i̇çerikler)'e, **Pano düzeni** [Düzen](#6-düzen)'e götürür.

![Ana sayfa: Duyuru ekle düğmesi, panonun durumu ve duyuru listesi](rehber/ana-sayfa.png)

## 3. Duyuru ekleme

Duyuru; başlık, kısa metin ve istersen bir resimden oluşur. Başlığı yazıp kaydetmen yeter, gerisi isteğe bağlıdır.

1. **Duyuru ekle**'ye bas (ya da soldaki **Ekle** > **Duyuru**).
2. **Başlık** ve **Açıklama** alanlarını doldur. Sağdaki **Önizleme** duyurunun panoda nasıl duracağını gösterir. **Büyük alan** ve **Köşe** düğmeleri farklı kutu boyutlarını dener.
3. **Kayıt türü** için **Yayınla** ya da **Taslak** seç. Taslak panoda görünmez.
4. **Kaydet**'e bas.

![Duyuru ekle formu: başlık, açıklama, Yayınla ve Taslak seçimi, sağda önizleme](rehber/duyuru-ekle.png)

İki bölüm kapalı gelir:

- **Zamanlama ve kayan yazı**: **Ne zaman başlasın** ve **Ne zaman kalksın** alanları yayın aralığını belirler. Bitişi boş bırakırsan duyuru sen kaldırana kadar durur. **Kayan yazıda da çıksın** anahtarı duyuruyu panonun altındaki kayan yazıya da koyar.
- **Görünüm**: **Şablon seç** (Toplantı, Sınav, Etkinlik, Kayıp eşya), **Gün ve yer**, **Resim ekle**, **Görsel arşivi ve gösterim süresi**, **Önemli (kırmızı etiket)** anahtarı ve **Duyuru rengi** burada durur.

![Zamanlama ve Görünüm bölümleri açık: tarihler, resim ekleme, önemli anahtarı ve renk seçimi](rehber/duyuru-ayrinti.png)

**Tarih seçici**

Tarih ve saat alanları aynı seçiciyi kullanır.

1. Alana bas. Seçici açılır.
2. Üstten ayı ve yılı, sonra günü seç. Saat de gerekiyorsa **Saat** alanını doldur.
3. **Seç**'e bas. Seçtiğin gün, **Seç**'e basana kadar forma yazılmaz.
4. **Bugün** bugünü seçer, **Temizle** tarihi siler, ✕ vazgeçer.

![Tarih seçici: ay ve yıl listeleri, gün tablosu, saat alanı, Bugün, Temizle ve Seç düğmeleri](rehber/tarih-secici.png)

**Kaydedilmemiş değişiklik**

Formu doldurup kaydetmeden başka sayfaya geçmeye çalışırsan OpenBoard sorar: **Düzenlemeye dön**, **Değişiklikleri bırak** ya da **Kaydet ve devam et**. Tarayıcı sekmesini kapatırken de uyarır. Bu uyarı tüm düzenleme ekranlarında aynıdır.

![Kaydedilmemiş değişiklikler var penceresi: üç seçenek](rehber/kaydedilmemis-uyari.png)

> İpucu: Metin uzunsa önizlemeye bak. Pano küçük kutuda uzun metni küçültür, kısa cümle her ekranda daha okunur.

## 4. Fotoğraf, video, YouTube ve sunu ekleme

Duyuru yazmadan doğrudan görsel, video, YouTube bağlantısı ya da sunu da ekleyebilirsin. Hepsi **Ekle** düğmesinden başlar.

1. Sol menüde **Ekle**'ye bas (telefonda alt çubuktaki **Ekle**). **Ne eklemek istiyorsunuz?** penceresi açılır.
2. Eklemek istediğin türü seç.

![Ne eklemek istiyorsunuz penceresi: Duyuru, Resim ya da video, YouTube videosu, Sunu](rehber/ekle-menu.png)

**Resim ya da video**

1. **Resim ya da video**'yu seç.
2. Dosyayı kutuya bırak ya da tıklayıp seç. Birden çok dosya seçebilirsin. Resim için JPG, PNG, WEBP; video için MP4, WEBM kullan.
3. Yükleme çubuğu **Eklendi** yazınca **Bitti**'ye bas.
4. Daha önce yüklediğin bir dosyayı yeniden kullanmak için **Daha önce yüklenenlerden seç**'e bas.

![Resim ya da video ekleme penceresi: dosya bırakma alanı](rehber/ekle-resim.png)

Yüklediğin resim ya da videoyu [İçerikler](#5-i̇çerikler) sayfasından açıp düzenlersin. Videoda ses, fon müziği ve görünme zamanı da orada ayarlanır.

**YouTube videosu**

1. **YouTube videosu**'nu seç.
2. **Video bağlantısı** alanına `youtube.com` ya da `youtu.be` ile başlayan adresi yapıştır. Doğru bağlantıda videonun küçük resmi görünür.
3. İstersen **Başlık** yaz, sonra **Ekle**'ye bas. Bağlantı YouTube'a benzemiyorsa ekran uyarır.

![YouTube videosu ekleme penceresi: Video bağlantısı ve Başlık alanları](rehber/ekle-youtube.png)

**Sunu ve PDF**

1. **Sunu**'yu seç.
2. PowerPoint (`.pptx`, `.ppt`), ODP ya da PDF dosyasını kutuya bırak. OpenBoard dosyayı sayfa sayfa resme çevirir.
3. Yükleme bitince **Bitti**'ye bas.
4. **İçerikler**'de sunuyu bul. Her sayfanın kaç süre kalacağını sunu satırında ayarlarsın: tek bir süre yaz ya da sayfa sayfa ayrı süre ver. Boş bıraktığın sayfa genel süreyi kullanır.

![Sunu ekleme penceresi: dosya bırakma alanı ve animasyon uyarısı](rehber/ekle-sunu.png)

> İpucu: Sunudaki animasyonlar aktarılmaz. Animasyonlu sunuyu PowerPoint'ten video olarak kaydedip **Resim ya da video** ile yükle.

## 5. İçerikler

İçerikler, panoya koyduğun her şeyin listesidir: duyurular, resimler, videolar, YouTube bağlantıları, sunular ve turnuvalar. Dosyaların kendisi **İçerik deposu**ndadır.

**Liste**

1. Soldaki menüden **İçerikler**'i aç.
2. Soldaki açılır listeyle durumu süz: **Tümü**, panoda olanlar, taslaklar, zamanı gelecekler, süresi geçmişler.
3. **Ara** kutusuna içeriğin adından bir parça yaz; liste daralır.
4. Satırın sağında içeriğin durumu yazar (**Panoda**, **Taslak**). Satırın üstüne basınca içerik düzenlemeye açılır.
5. **Kullanıldığı yerler** satırındaki **Düzen'de düzenle** bağlantısı seni ilgili kutuya götürür.

![İçerikler sayfası: durum süzgeci, arama kutusu ve içerik satırları](rehber/icerikler.png)

**İçeriği düzenleme**

Bir satıra basınca **İçeriği düzenle** ekranı açılır. Fotoğraf ve videoda şu bölümler vardır:

- **İçerik adı** ve kapalı **Dosyalar** bölümü: dosya ekleyip çıkarır, sıralar, her dosyaya süre verirsin.
- **Ses**: **Videonun kendi sesi** anahtarı video sesini açar ve kapatır. Sesli video oynarken fon müziği tamamen durur, video bitince kaldığı yerden devam eder.
- **Fon müziği**: **Yok**, **Kütüphaneden seç** (Müzik sayfasındaki parçalar) ya da **Dosya yükle**. Fon müziği yalnız bu içerik ekrandayken çalar.
- **Ne zaman görünsün**: **Her zaman**, **Teneffüslerde**, **Ders sırasında** ya da **Belirli saatler**. **Teneffüslerde**'yi seçince hangi teneffüslerde görüneceğini (**Hepsi** ya da tek tek **1. teneffüs · 09:10** gibi) işaretlersin. Liste zil saatlerinden gelir; önce [zil saatlerini](#14-ayarlar) girmen gerekir.
- **Diğer ayarlar**: kadraj, video kırpma ve tarih aralığı gibi ayrıntılar.
- **Kaydet**: hepsini birlikte kaydeder.

![İçerik düzenleme: Videonun kendi sesi, fon müziği seçenekleri ve teneffüs seçimi](rehber/icerik-duzenle.png)

**İçerik deposu**

1. **İçerikler** sayfasında **İçerik deposu**'na bas.
2. **Dosya yükle** ile yeni dosya ekle. Aynı anda yüklediğin dosyalar bir grup olarak birlikte bulunur.
3. **Dosya ara** kutusuna dosya adından bir parça yaz.
4. Tarih listesinden **Bugün**, **Bu hafta**, **Bu ay** ya da **Tarih aralığı** seçerek eklenme tarihine göre süz. **En yeni önce** ve **En eski önce** sırayı değiştirir.
5. Dosyaya basınca ayrıntısı açılır: nerede kullanıldığı, boyutu, eklenme zamanı. Bir içerikte kullanılan dosya silinemez; önce o içerikten çıkar.

![İçerik deposu: dosya adıyla arama sonucu](rehber/icerik-deposu-ara.png)

![İçerik deposu: dosya listesi, tarih süzgeci ve sıralama](rehber/icerik-deposu.png)

> İpucu: Duyuruyu silmek yerine **Taslak** yap. Gelecek yıl aynı duyuruyu yeniden yazmak zorunda kalmazsın.

## 6. Düzen

Düzen, panonun ekranda nasıl bölündüğünü belirler: hangi kutu nerede, ne kadar büyük, ne zaman görünür. Her kutu saat, hava, dönen içerik gibi ayrı bir parçadır.

![Düzen sayfası: panonun küçük hali ve Seçili kutu seçimi](rehber/duzen.png)

**Kutu seçme ve ekleme**

1. Soldaki menüden **Düzen**'i aç.
2. Önizlemede bir kutuya bas ya da sağdaki **Seçili kutu** listesinden seç. Kutunun ayarları sağda açılır.
3. Kutuyu taşımak için önizlemede sürükle. Boyutlandırmak için kenarındaki ok tutamaçlarını sürükle.
4. **+ Kutu ekle** yeni kutu ekler. Boş yer yoksa "Yeterli boş alan yok" uyarısı çıkar; önce başka bir kutuyu kaldır ya da küçült.
5. **Hazır düzen** menüsü hazır bir düzenle başlamanı sağlar. **Varsayılana dön** okulun başlangıç düzenini getirir.
6. Kutuyu düzenden çıkarmak için panelin altındaki **Kaldır**'a bas.

![+ Kutu ekle menüsü: kutu türleri](rehber/duzen-kutu-ekle.png)

**Dönen içerik kutusu**

Seçili kutu **Dönen içerik** ise **Bu kutuda sırayla gösterilenler** listesi görünür.

1. **Tüm içerikler** panodaki bütün içerikleri İçerikler sayfasındaki sırayla gösterir. **Seçtiklerim** yalnız seçtiklerini gösterir.
2. **Seçtiklerim**'de her satırda küçük resim, ad, sıra okları, süre ve ✕ vardır. Sırayı okla ya da sürükleyerek değiştirir, süreye basıp saniyeyi yazarsın. Videoda süre "Sonuna kadar" olarak görünür.
3. **Tümünü göster** listenin tamamını açar (uzun listede kısa bir bölüm görünür).
4. **İçerik ekle** üç seçenek sunar: **İçeriklerden seç**, **Depodan seç** ve **Modül seç**.
5. **Konum ve boyut** kapalı bölümü kutunun yerini ve boyutunu sayıyla verir.
6. **Görünüm** altındaki **Görünme zamanı** kutunun ne zaman görüneceğini belirler: **Her zaman**, **Teneffüslerde**, **Öğle arasında**, **Ders sırasında** ya da **Belirli saatler**. Bu seçenekler [zil saatlerine](#14-ayarlar) bağlıdır.

![Dönen içerik kutusunun paneli: Seçtiklerim listesi, İçerik ekle, Konum ve boyut, Görünüm](rehber/duzen-kutu-paneli.png)

![İçerik ekle seçenekleri: İçeriklerden seç, Depodan seç, Modül seç](rehber/duzen-icerik-ekle.png)

**Önizleme saati**

Kutuların belirli bir saatte nasıl görüneceğini denemek için **Önizleme saati** satırında **Saat seç**'e bas ve saati yaz. **Şimdi** gerçek saate döner. Bu yalnız önizlemedir, panoyu etkilemez.

**Kaydetme**

Düzeni değiştirince başlığın yanında "Taslak · yayınlanmamış değişiklik var" yazar. **Kaydet** düzeni kaydeder ve panoya gönderir; pano birkaç saniye içinde yeni düzeni gösterir. Kaydetmeden başka sayfaya geçersen OpenBoard sorar.

> İpucu: Yanlış kaydettiysen [Geçmiş](#15-geçmiş-ve-geri-alma) sayfasından önceki düzene dönersin.

## 7. Ek kutular

Ek kutular, kendi verini girdiğin kutulardır. Veriyi **Düzen** sayfasında kutuyu seçince açılan panelde girersin.

1. **Düzen**'i aç, **+ Kutu ekle**'ye bas ve ek kutuyu seç.
2. Kutunun panelinde **İçerik** altındaki satırları aç ve doldur. Satır eklemek ve silmek için panelin düğmelerini kullan.
3. **Kaydet**'e bas. Düzenle birlikte kutunun verisi de panoya gider.

![Nöbetçi öğretmenler kutusunun paneli: satır açılınca Ad, Yer ve Gün alanları](rehber/ek-kutu-genel.png)

| Kutu | Ne gösterir | Satırda doldurduğun alanlar |
|---|---|---|
| Nöbetçi öğretmenler | Günlere göre nöbet listesi | Ad / başlık, Yer, Gün |
| Sınav takvimi | Yaklaşan sınavlar | Ad / başlık, Tarih, Sınıf, Saat (isteğe bağlı) |
| Geri sayım | Bir tarihe kalan gün | Ad / başlık, Tarih |
| Günün sözü | Bir söz ve sahibi | Metin, Ad / başlık |
| Etkinlik takvimi | Yaklaşan okul etkinlikleri | Ad / başlık, Tarih, Saat (isteğe bağlı), Yer |
| Başarılarımız | Öğrenci başarıları | Ad / başlık, Derece, Sınıf, Metin, Fotoğraf (isteğe bağlı) |
| Doğum günleri | Doğum günü olanlar | Ad / başlık, Tarih |
| Foto ve video galerisi | Dönen fotoğraflar ve videolar | Ad / başlık, Fotoğraf ya da video |
| Karekod | Bir bağlantının karekodu | Bağlantı, Başlık |

Tarih alanları yalnız gün seçer; yukarıdaki [tarih seçici](#3-duyuru-ekleme) kullanılır. Fotoğraflar İçerik deposundan seçilir. Depoda fotoğraf yoksa önce [İçerikler](#5-i̇çerikler) sayfasından yükle. Uzun sözler küçük kutularda küçülür; kısa söz yaz ya da kutuyu büyüt.

Veri girmen gerekmeyen kutular da vardır: **Saat ve tarih**, **Üst bar ve logo**, **Anlık hava**, **24 saat hava**, **Okul haberleri**, **Ders zili** (veriyi **Ayarlar > Zil saatleri**'nden alır) ve **Kayan yazı**. Müzik kutusu çalma listesini [Müzik](#12-müzik) sayfasından alır.

## 8. Kayan yazı

Kayan yazı, panonun altında akan tek satırlık şerittir. Neyin akacağını kaynak kaynak seçersin.

1. **Düzen**'de **Kayan yazı** kutusunu seç. Yoksa **+ Kutu ekle** > **Kayan yazı ekle**.
2. **Kaynaklar** listesinde her kaynağın anahtarını aç ya da kapat: **Duyurular**, **Okul haberleri**, **Nöbetçi öğretmenler**, **Yaklaşan sınavlar**, **Etkinlikler**, **Doğum günleri** ve **Hava**.
3. Sıralamak için satırı sürükle ya da yukarı ve aşağı oklarını kullan. Şerit kaynakları bu sırayla akıtır.
4. **Elle yazılan metinler** altında **Metin ekle** ile kendi cümleni ekle. Her metni ayrı ayrı kapatıp silebilirsin.
5. **Önizleme** şeritte şu an akacak metni gösterir.
6. **Kaydet**'e bas.

![Kayan yazı kutusunun paneli: kaynak anahtarları, sıralama okları, elle yazılan metinler ve önizleme](rehber/kayan-yazi.png)

Duyurunun şeritte çıkması için duyuruda **Kayan yazıda da çıksın** anahtarı açık olmalıdır. Hiçbir kaynak metin üretmiyorsa şerit panoda görünmez. Okul haberleri kapalıysa ve başka kutu da haber kullanmıyorsa OpenBoard haberleri hiç çekmez.

## 9. Takvim

Takvim, hangi içeriğin hangi gün ve saatte panoda olduğunu tek bakışta gösterir. Çakışmaları ve gereğinden uzun dönüşleri buradan yakalarsın.

1. **Ayarlar**'ı aç, **Pano** grubunda **Yayın takvimi**'ni seç.
2. **Hafta** ve **Ay** düğmeleriyle görünümü seç. ‹ ve › oklarıyla önceki ve sonraki döneme geç, **Bu hafta** ile bugüne dön. **Takvim başlangıcı** alanından gün seçebilirsin.
3. Her satır bir kutudur (**Dönen içerik**, **Turnuva**, **Kayan yazı** gibi). Çubuklar içeriklerin hangi günlerde ve saatlerde göründüğünü gösterir. Kırmızı sütun bugündür.
4. **Bir turun süresi** satırı, o günkü içerik dönüşünün kaç dakika sürdüğünü gösterir.
5. En alttaki uyarılar **Önemli duyuru çakışması**nı (bir günde üç ya da daha fazla önemli duyuru) ve **Tur süresi**ni (dönüş çok uzadığında) bildirir.

![Yayın takvimi: haftalık görünüm, kutulara göre içerik çubukları ve tur süresi](rehber/takvim.png)

> İpucu: Tur 2 dakika 30 saniyeyi geçerse izleyen kişi aynı duyuruyu görmek için çok bekler. Gereksiz içeriği kaldır ya da sürelerini kısalt.

## 10. Turnuvalar

OpenBoard'da turnuvayı iki yoldan kurarsın. Okul içi küçük bir turnuvayı bu sayfadan kurup skorunu burada girersin. Daha kapsamlı bir turnuvayı (gruplar, fikstür, gol krallığı) hocanın bilgisayarındaki Turnuva Masası programıyla yönetip panoya gönderirsin; bunu [Turnuva Masası](#11-turnuva-masası) bölümü anlatır.

**Turnuva oluşturma**

1. Soldaki menüden **Turnuvalar**'ı aç ve **+ Yeni turnuva**'ya bas.
2. **1. Tür** adımında bir tür seç: **Tek eleme**, **Çift eleme**, **Lig** ya da **Grup + eleme**. **Devam**'a bas.

![Turnuva türü seçimi: Tek eleme, Çift eleme, Lig, Grup + eleme](rehber/turnuva-tur.png)

3. **2. Takımlar ve kura** adımında turnuvanın adını ve takımları yaz. Yeni takım için **+ Takım ekle**, sırayı değiştirmek için ⠿ tutamacı, çıkarmak için ✕ kullanılır. **Karıştır (kura çek)** takımları rastgele sıralar. **Devam**'a bas.

![Takımlar ve kura adımı: başlık, takım listesi ve Karıştır (kura çek)](rehber/turnuva-takim.png)

4. **3. Kontrol** adımında ad, takım sayısı ve ilk karşılaşmaları kontrol et. Doğruysa **Yayınla**'ya bas. Yanlış varsa **Geri** ile düzelt.

![Kontrol adımı: turnuva özeti ve ilk karşılaşmalar](rehber/turnuva-kontrol.png)

**Skor girme**

1. **Turnuvalar** sayfasında turnuvanın satırındaki **Skor gir**'e bas.
2. Turlar başlıklı bölümlerdir. Sıradaki tur açık gelir; biten ve henüz başlamayan turlar kapalıdır. Bir tura basınca açılır.
3. Maçın iki skor kutusuna sayıyı yaz. İstersen maçın tarih ve saatini de gir.
4. Sayfanın altındaki tek **Kaydet**'e bas. Hangi maçlar kaydedilmediyse o maç hata mesajında belirtilir. Elemede iki takımın skoru eşit olamaz.
5. Biten bir maçın sonucunu değiştirirsen, sonraki turlar etkilendiği için OpenBoard önce onay ister.
6. Sağdaki **Pano önizlemesi** turnuvanın panoda nasıl göründüğünü gösterir.

![Skor girme ekranı: tur tur maçlar, skor kutuları, tek Kaydet ve pano önizlemesi](rehber/turnuva-skor.png)

**Kutuda gösterim**

Turnuvanın panoda nasıl görüneceği, kutuya aittir. **Düzen**'de **Turnuva** kutusunu seçip **Hangi turnuva** listesinden turnuvayı seç. **En son turnuva** seçili kalırsa kutu hep en yeni turnuvayı gösterir. **Turnuvalar için ortak görünüm** altındaki seçenekler (ağaç, liste, yaklaşan maçlar, son sonuçlar) o kutudaki turnuvalar için geçerlidir. İki kutuda aynı turnuvayı farklı biçimde gösterebilirsin; birini değiştirmek ötekini etkilemez.

> İpucu: Ağaç görünümü küçük kutuda sıkışır. Kutu küçükse liste, büyükse ağaç seç.

## 11. Turnuva Masası

Turnuva Masası, turnuvayı yönetmek için ayrı bir programdır: tek bir HTML dosyası olarak gelir, internet gerekmez. Turnuvayı hocanın bilgisayarında kurarsın; OpenBoard'a gönderince panoda görünür. Skoru değiştirdikçe yeniden gönderirsin.

Okuldaki örnekte **9-10 karışık** ve **11-12 karışık** gruplar aynı turnuvadadır. Gruptan çıkan takımlar eleme ağacına geçer ve birbirleriyle oynar. Bu, OpenBoard'a tek turnuva ve tek yedek dosyası olarak gider.

**Hazırlık (yönetimde, bir kez)**

1. **Turnuvalar** sayfasının üstündeki **Turnuva Masası** bölümüne bak.
2. **Turnuva Masası'nı indir**'e bas. İnen `TurnuvaMasasi.html` dosyasını turnuvayı yönetecek bilgisayara (örneğin beden eğitimi hocasının bilgisayarı) gönder.
3. **OpenBoard adresi** alanında tahtanın okul ağındaki adresi yazar. Birden fazla adres çıkıyorsa tahtayla hocanın bilgisayarının ortak olduğu ağı seç.
4. **Anahtar üret**'e bas. Yayın anahtarı ve **Bağlantı bilgisi** üretilir. **Bağlantıyı kopyala**'ya bas (ya da karekodu kullan).
5. Anahtarın tamamı yalnız üretildiği oturumda görünür. Sayfayı yenilersen anahtarı yeniden görmek için **Yenile**'ye basman gerekir. **İptal et** anahtarı geçersiz kılar; panodaki son turnuva silinmez.

![Yönetimde Turnuvalar sayfası: Turnuva Masası bölümü, anahtar, karekod ve gelen turnuvalar](rehber/turnuva-masasi-yonetim.png)

**Hocanın bilgisayarında**

1. `TurnuvaMasasi.html` dosyasını tarayıcıda aç (çift tıkla). Gruplarını, takımlarını, fikstürünü ve skorlarını burada girersin. Turnuva bilgisayarda otomatik kaydedilir.
2. Üstteki **Grup aşaması** sekmesinde grupları ve takımları, **Fikstür oluştur** ile maçları hazırla. Gruplar bitince **Çıkan takımları eleme ağacına aktar**'a basarsan, gruptan çıkanlar **Eleme ağacı** sekmesine geçer.

![Turnuva Masası programı: Grup aşaması, Eleme ağacı, Oyuncular sekmeleri ve Panoya yayınla düğmesi](rehber/turnuva-masasi-program.png)

3. Panoya göndermek için üstteki **Bağlantı**'ya bas. **Bağlantı bilgisi** kutusuna yönetimden kopyaladığın bilgiyi yapıştır. Adres ve anahtar kendiliğinden dolar.
4. **Bağlantıyı dene**'ye bas. "Bağlantı hazır" yazarsa yoluna girmiştir.
5. İlk gönderimde ve sonrakilerde **Panoya yayınla**'ya bas. Kapatmak için **Kapat**'a bas.

![Panoya bağlan penceresi: Bağlantı bilgisi, Pano adresi, anahtar, Bağlantıyı dene ve Panoya yayınla](rehber/turnuva-masasi-baglanti.png)

Skor girdikçe **Panoya yayınla**'ya yeniden basarsın; pano turnuvanın son halini alır.

**Ağ çalışmazsa: yedek dosyası**

1. Turnuva Masası'nda **Yedeği indir**'e bas. `turnuva-yedek-….json` adlı tek bir dosya iner. Bütün turnuva bu dosyadadır.
2. Dosyayı USB bellekle ya da mesajla yönetim yapan kişiye ilet.
3. Yönetimde **Turnuvalar** sayfasının altındaki **Dosyadan yükle** bölümünde **Yedek dosyası**'nı seç. Turnuvanın adı, takım sayısı ve oynanan maç sayısı görünür.
4. **Nereye kaydedilsin?** listesinde ilk yüklemede **Yeni turnuva olarak ekle** çıkar. Sonraki yüklemelerde **Mevcut turnuvayı güncelle**'yi seç; böylece panoda ikinci bir turnuva oluşmaz.
5. **Yükle**'ye bas. Dosya panodakinden eskiyse OpenBoard açıkça onay ister.

![Dosyadan yükle: yedek dosyasının özeti, hedef seçimi, Vazgeç ve Yükle düğmeleri](rehber/turnuva-masasi-dosya.png)

**Panoda gösterme**

Yönetimde **Gelen turnuvalar** altında yayınlar listelenir. Panoda görünmesi için bir kutuya bağlamak gerekir.

1. **Düzen**'i aç, **Turnuva** kutusunu seç (yoksa **+ Kutu ekle**).
2. **Hangi turnuva** listesinden gelen turnuvayı seç. Liste **Turnuva Masası** ve **OpenBoard** diye ikiye ayrılır.
3. **Seçili kutunun görünümleri** listesine görünüm ekle, **Kaldır** ile çıkar, okla sırala. Görünümler sırayla döner. Kullanabileceklerin: **Grup tabloları**, **Fikstür**, **Eleme ağacı**, **Gol krallığı**, **Gol sıralaması**, **Cezalı oyuncular**, **Takım istatistikleri**, **Kart ve fair-play**, **Bugünün maçları**, **Sıradaki maçlar**, **Son sonuçlar**, **Grup liderleri** ve **Şampiyon**. Boş kalan görünüm, veri gelene kadar atlanır.
4. **Görünüm süresi (saniye)**, **Maç tarihi** ve **Fikstür** seçenekleriyle ayrıntıyı ayarla. **Kaydet**'e bas.

Görünümler kutuya aittir. Aynı turnuvayı iki kutuya koyup birinde grup tablosunu, ötekinde eleme ağacını gösterebilirsin.

![Düzen'de Turnuva kutusunun paneli: Hangi turnuva, Seçili kutunun görünümleri ve ayarlar](rehber/duzen-turnuva-kutu.png)

![Panoda Turnuva Masası görünümleri: grup tablosu, eleme ağacı, sıradaki maç, son sonuç ve grup lideri](rehber/pano-turnuva-masasi.png)

**Okulda dikkat edilecekler**

- Hocanın bilgisayarı ile tahta **aynı okul ağında** olmalı. Misafir ağı ve kablosuz ağ ayrıysa bağlantı kurulmaz.
- Güvenlik duvarı ya da okul filtresi tahtaya gelen bağlantıyı kesebilir. **Panoya ulaşılamadı** uyarısı çıkarsa tahtanın açık olduğunu, adresi ve güvenlik duvarını kontrol et.
- Tahtanın adresi (IP) değişirse bağlantı kopar. Yönetimde yeni **OpenBoard adresi**ni görüp **Bağlantıyı kopyala** ile yeni bağlantı bilgisini hocaya ver. Mümkünse tahtaya sabit adres tanımlat.
- Chrome, yerel ağdaki adrese bağlanmadan önce izin sorabilir. **İzin ver**'i seç.
- Yayın alındısı tahtanın açık olduğunu göstermez; yalnız bilginin OpenBoard'a ulaştığını gösterir.

## 12. Müzik

Müzik sayfası, panodan teneffüslerde ve istediğin saat aralıklarında müzik çalmanı sağlar. Ses tahtadaki bilgisayardan çıkar. İki liste vardır: **Müzik kutusu** (teneffüs müziği) ve **Fon müziği**.

![Müzik sayfası: Müzik kutusu ve Fon müziği listeleri, çalma ayarları](rehber/muzik.png)

**Müzik kutusu**

1. Soldaki menüden **Müzik**'i aç, **Müzik kutusu**'nu seç.
2. **Parça yükle** ile MP3 ya da M4A dosyalarını ekle. Ad, sanatçı ve süre listede görünür. **Dinle** parçayı bu cihazda dener.
3. Parçaları ↑ ve ↓ ile sırala, **Çıkar** ile listeden çıkar.
4. **Ne zaman çalsın** altından teneffüsleri seç (aşağıya bak).
5. **Diğer ayarlar**'da günleri, çalma sırasını (**Sırayla** ya da **Karışık**), ses düzeyini ve panodaki müzik düğmesini ayarlarsın.
6. En alttaki **Kaydet**'e bas. Liste ve zamanlama birlikte kaydedilir.
7. **Panoda şimdi** bölümünde **Çal**, **Sonraki** ve **Durdur** düğmeleriyle çalmayı deneyebilirsin.

**Fon müziği**

Fon müziği, teneffüs müziğinden ayrı tutulan sakin müzik listesidir.

1. **Fon müziği**'ni seç, parçaları yükle ve **Fon müziği açık** anahtarını aç.
2. **Ne zaman çalsın** altında iki yol vardır: **Teneffüslerde** ya da **Saat aralığında** (**Sabah başlangıcı** ve **Akşam bitişi**).
3. **Kaydet**'e bas.

**Hangi teneffüslerde çalsın**

**Teneffüslerde**'yi seçince zil saatlerinden gelen liste açılır: **Hepsi** ya da **1. teneffüs · 09:10**, **2. teneffüs · 10:00** gibi tek tek seçim. Liste boşsa önce [zil saatlerini](#14-ayarlar) gir.

![Fon müziği: Teneffüslerde seçili, teneffüs listesi ve saat sınırları](rehber/muzik-fon.png)

Sesli video ya da ders başlangıcı gelince müzik kendiliğinden susar.

> İpucu: Müzik kutusunu panoda göstermek istersen **Düzen**'e müzik kutusunu ekle. Pano kenarında müzik düğmesi çıkar, dokununca panel açılır, 30 saniye dokunulmazsa kapanır.

## 13. Acil duyuru

Acil duyuru tüm panonun yerine geçer ve yazdığın metni bütün ekranda gösterir. Yalnız acil durumlarda kullan.

1. **Acil duyuru** düğmesine bas. Düğme sol menüde ve telefonda üst çubukta durur.
2. **Mesaj** alanına metni yaz. Sağdaki **Pano önizlemesi** duyurunun nasıl görüneceğini gösterir.
3. **Kapalı** ya da **Yayında**'yı seç. **Yayında** yapınca duyuru panoyu kaplar.
4. **Diğer ayarlar** altında uyarı sesini ve bitiş zamanını seçersin. Bitiş vermezsen duyuru sen kapatana kadar durur.
5. **Kaydet**'e bas. OpenBoard yayına almadan önce tam metni gösterip onay ister.
6. Durum geçince **Kapalı** seçip **Kaydet**'e bas.

![Acil duyuru: Mesaj alanı, Kapalı ve Yayında seçimi, canlı önizleme](rehber/acil.png)

> İpucu: Acil duyuru yayındayken pano normal içeriği göstermez. Bitiş zamanı vermeyi unutma.

## 14. Ayarlar

Ayarlar dört grupta toplanır: **Okul ve saatler**, **Pano**, **Sistem** ve **Güvenlik ve yedek**. Sağ üstteki **Geçmiş** düğmesi [geçmiş](#15-geçmiş-ve-geri-alma) sayfasını açar. Her sekmede kendi **Kaydet** düğmesi vardır.

**Okul ve saatler**

*Okul bilgisi:* **Okul adı**, **İl** ve **İlçe** ilk açılışta görünür. **Diğer ayarlar** altında okul sitesi (haberlerin kaynağı), **Hava durumu konumu**, **Özel ad sözlüğü ve gösterim süresi** ve **Okul logosu** vardır. Logoyu seçmek yalnız dosyayı hazırlar; **Kaydet**'e basana kadar pano değişmez.

![Ayarlar, Okul bilgisi sekmesi: okul adı, il ve ilçe](rehber/ayar-okul.png)

*Zil saatleri:* **Hafta içi** ve **Cuma** düğmeleriyle iki program tutarsın. Her dersin satırı kapalıdır: ders adı, saat aralığı ve sonraki teneffüs süresi yazar. Satırı açınca başlangıç ve bitişi değiştirirsin. **+ Ders ekle** yeni ders ekler. Cuma günü farklıysa **Cuma programı ekle**'ye bas. **Teneffüslerde**, **Öğle arasında** ve **Ders sırasında** seçenekleri ile müzik bu saatlere bağlıdır.

![Zil saatleri sekmesi: hafta içi dersleri ve teneffüs süreleri](rehber/ayar-zil.png)

*Tahta saatleri:* **Genel ses düzeyi** kaydırıcısı panonun sesini ayarlar. Tahtanın açılış ve kapanış saatlerini bu sayfadan değil, tahta bilgisayarındaki OpenBoard uygulamasının Ayarlar bölümünden değiştirirsin. **Gelişmiş** altında video dönüştürücü, LibreOffice ve Poppler programlarının yolları durur; video ve sunu dönüşümü çalışmıyorsa yolları buraya yaz.

![Tahta saatleri sekmesi: genel ses düzeyi ve pano önizlemesi](rehber/ayar-tahta.png)

**Pano**

Bu grup [Yayın takvimi](#9-takvim)ni içerir.

**Sistem**

**Ek programlar** altında video dönüştürücü, LibreOffice ve Poppler'ın bulunup bulunmadığı görünür; **Yeniden ara** tekrar arar. **Güncelleme** ve **Günlükler** altındaki düğmeler (**Güncellemeleri denetle**, **Masaüstüne kısayol ekle**, günlükler) yalnız tahtadaki masaüstü uygulamasında çalışır.

![Sistem sekmesi: ek programlar, güncelleme ve günlükler](rehber/ayar-sistem.png)

**Güvenlik ve yedek**

*Şifre değiştir:* **Mevcut şifre**, **Yeni şifre** ve **Yeni şifre (tekrar)** alanlarını doldurup **Kaydet**'e bas. İki yeni şifre uyuşmazsa alanın altında uyarı çıkar.

![Şifre değiştir sekmesi: mevcut şifre, yeni şifre ve tekrar alanları](rehber/ayar-sifre.png)

*Yedek:* **Yedeği indir** içerikleri, ayarları ve medyayı tek dosya olarak indirir. **Son yedek** satırı en son yedeğin zamanını gösterir. **Otomatik haftalık yedek** anahtarını açıp **Kaydet**'e basarsan sunucu haftada bir yedek alır. Geri yüklemek için **Geri yükle** kutusuna yedek dosyasını bırak; yüklemeden önce yedeğin tarihi, okulu ve içerik sayısı görünür.

![Yedek sekmesi: Yedeği indir, otomatik haftalık yedek ve Geri yükle](rehber/ayar-yedek.png)

> Dikkat: Geri yükleme geri alınamaz. Mevcut içerikler, medya ve ayarlar yedekteki verilerle değişir. Yüklemeden önce güncel bir yedek al.

## 15. Geçmiş ve geri alma

Geçmiş, yönetimde yapılan değişiklikleri tarih sırasıyla listeler ve yanlış yapılanı geri almanı sağlar.

1. **Ayarlar**'ı aç, sağ üstteki **Geçmiş**'e bas.
2. **Tür** listesi ve **Tarih** alanıyla kayıtları süz.
3. Kayıtlar güne göre gruplanır; her satırda saat ve yapılan işlem yazar. Satırı açınca ayrıntısı ve **Geri al** düğmesi görünür.
4. Liste 20'şer kayıt gelir. Daha eskileri için en alttaki **Daha fazla göster**'e bas.

![Geçmiş sayfası: tür ve tarih süzgeci, güne göre kayıtlar](rehber/gecmis.png)

> İpucu: Düzeni bozduysan türü düzen olarak süz, **Düzen yayınlandı** kaydından önceki duruma dön.

## 16. Telefonda kullanım

Yönetim ekranı telefon ekranına uyar. Duyuru eklemek, skor girmek ve acil duyuru vermek için tahtanın başına gitmen gerekmez.

1. Telefonundan yönetim adresini aç ve şifrenle gir (bkz. [Yönetime giriş](#1-yönetime-giriş)).
2. Alttaki çubukta **Ana sayfa**, **Ekle**, **İçerikler** ve **Daha fazla** düğmeleri durur. Üstte **Acil duyuru** her zaman görünür.
3. **Duyuru ekle**'ye bas, başlığı yaz ve **Kaydet**'e bas.
4. **Daha fazla** menüsü **Turnuvalar**, **Müzik**, **Düzen**, **Ayarlar**, **Hakkında** ve **Çıkış**'ı açar.

![Telefonda ana sayfa: Duyuru ekle düğmesi, pano durumu ve alttaki menü çubuğu](rehber/telefon-ana.png)

![Telefonda Daha fazla menüsü: Turnuvalar, Müzik, Düzen, Ayarlar, Hakkında, Çıkış](rehber/telefon-menu.png)

![Telefonda duyuru ekleme formu](rehber/telefon-duyuru.png)

> İpucu: Düzen sayfasında kutuları sürükleyip boyutlandırmak masaüstünde daha rahattır. Telefonda duyuru, skor ve acil duyuru işlerini yap.
