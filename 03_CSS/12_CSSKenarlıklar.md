# CSS Kenarlıklar, Outline ve Gölgeler (Borders, Outline & Shadows)

CSS'te bir elementin görünümünü yalnızca arka plan rengi veya boyutları belirlemez. Elementin çevresindeki kenarlıklar, köşelerin şekli, odak göstergeleri ve gölgeler de tasarımın önemli parçalarıdır.

Örneğin bir ürün kartında ince bir kenarlık, bir butonda yuvarlatılmış köşeler veya bir form alanında klavye odağını gösteren bir outline kullanılabilir.

Bu bölümde CSS'in border, outline ve box-shadow özelliklerini, aralarındaki farkları ve gerçek projelerde nasıl kullanıldıklarını inceleyeceğiz.

```
    .card {
        padding: 24px;
        background-color: #ffffff;

        border: 1px solid #e5e2da;
        border-radius: 12px;

        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
    }
```

Bu örnekte:
- border kartın kenarlığını oluşturur.
- border-radius köşeleri yuvarlatır.
- box-shadow kartın çevresine gölge ekler.

## CSS Kenarlıklar Nedir?
**CSS'te border** bir elementin padding alanı ile margin alanı arasında bulunan kenarlık bölgesini kontrol eder. 

Bu alanı 05_CSSBoxModel konusunda incelemiştik.
```
    ┌────────────────────────────────┐
    │             MARGIN             │
    │  ┌──────────────────────────┐  │
    │  │          BORDER          │  │
    │  │  ┌────────────────────┐  │  │
    │  │  │      PADDING       │  │  │
    │  │  │   ┌────────────┐   │  │  │
    │  │  │   │  CONTENT   │   │  │  │
    │  │  │   └────────────┘   │  │  │
    │  │  └────────────────────┘  │  │
    │  └──────────────────────────┘  │
    └────────────────────────────────┘
```

Kenarlıklar üç temel özellik üzerinden tanımlanır.

|Özellik                               |Görevi                                |
|--------------------------------------|--------------------------------------|
|border-width                          |Kenarlığın kalınlığını belirler       |
|border-style                          |Kenarlığın çizgi stilini belirler     |
|border-color                          |Kenarlığın rengini belirler           |

Bu özellikler ayrı ayrı kullanılabildiği gibi border shorthand ile tek satırda da yazılabilir.

### Temel Kullanım
```
    .box{
        border-width: 2px;
        border-style: solid;
        border-color: #7d8570;
    }
```

Aynı tanımın kısa hali: 
```
    .box{
        border: 2px solid #7d8570;
    }
```

**Önemli:** Kenarlığın görünmesi için genellikle *border-style* özelliğinin none dışında bir değer alması gerekir. Çünkü varsayılan değeri *none*'dır.

## `border-width` - Kenarlık Kalınlığı
`border-width`, elementin kenarlığının kalınlığını belirler.

### Temel Kullanım
```
    .box{
        border-style: solid;
        border-width:2px;
    }
```
Burada elementin dört kenarında 2px kalınlığında bir kenarlık oluşturulur.

### Kullanılabilecek Değerler
```
    .box-1 {
        border-width: 1px;
    }

    .box-2 {
        border-width: 0.2rem;
    }

    .box-3 {
        border-width: thin;
    }

    .box-4 {
        border-width: medium;
    }

    .box-5 {
        border-width: thick;
    }
```

|Değer          |Açıklama                                     |
|---------------|---------------------------------------------|
|thin           |İnce kenarlık                                |
|medium         |Orta kalınlıkta kenarlık                     |
|thick          |Kalın kenarlık                               |
|px,rem vb.     |Uzunluk birimleriyle belirlenen kalınlık     |

thin, medium ve thick değerlerinin kesin piksel karşılıkları tarayıcıya bağlıdır.

Daha kontrollü bir tasarım için genellikle uzunluk değerleri tercih edilir.

### Farklı Kenarlara Farklı Kalınlık
```
    .box{
        border-style: solid;
        border-width: 1px 2px 3px 4px;
    }
```

Dört değer sırasıyla şu kenarlara uygulanır:
```
            1px
            TOP
        ┌───────────┐
    4px │           │ 2px
    LEFT │           │ RIGHT
        └───────────┘
            3px
            BOTTOM
```

Bu sıralama CSS'teki margin ve padding shorthand mantığıyla aynıdır.

### Bir, İki, Üç ve Dört Değer Kullanımı
|Kullanım                       |Davranış                     |
|-------------------------------|-----------------------------|
|border-width: 2px;             |Dört kenar                   |
|border-width: 2px 4px;         |Üst-alt 2px, sağ-sol 4px     |
|border-width: 2px 4px 6px;     |ÜĞst 2px, sağ-sol 4px, alt 6px|
|border-width: 1px 2px 3px 4px  |Üst, sağ, alt, sol           |

Bu kuralı hatırlamak için saat yönünde ilerlediğimzi düşünebiliriz: `Top - Right - Bottom - Left`

### `border-style` - Kenarlık Stilleri
`border-style`, kenarlığın hangi çizgi biçiminde görüntüleneceğini belirler.

### Yaygın Değerler
|Değer      |Açıklama       |
|-----------|---------------|
|none       |Kenarlık çizilmez|
|hidden     |Kenarlığı gizler; tablo kenarlık çakışmalarında özel davranışı vardır|
|solid      |Düz çizgi      |
|dashed     |Kesikli çizgi  |
|dotted     |Noktalı çizgi  |
|double     |Çift çizgi     |
|groove     |Oyuk görünümü  |
|ridge      |Kabartma görünümü  |
|inset      |İçe gömülü görünüm |
|outset     |Dışa çıkıntılı görünüm |

### Örnekler
```
    .box-1 {
        border: 2px solid #333;
    }

    .box-2 {
        border: 2px dashed #333;
    }

    .box-3 {
        border: 2px dotted #333;
    }

    .box-4 {
        border: 4px double #333;
    }
```

Görünümün birleştirilmesi şeması:
```
    solid    ──────────────────

    dashed   ─── ─── ─── ─── ──

    dotted   · · · · · · · · · ·

    double   ══════════════════
```

**groove, ridge, inset** ve **outset** stilleri kenarlığın rengine ve tarayıcının çizim biçimine bağlı olarak üç boyutlu bir etki oluşturabilir.

Modern arayüzlerde en sık karşılaşılan stiller genellikle **solid, dashed ve dotted** değerleridir.


### Kenarlara Farklı Stil Uygulamak
```
    .box {
        border-width: 2px;
        border-color: #333;
        border-style: solid dashes dotted double;
    }
```

Bu örnekte üst, sağ, alt ve sol kenarlarda farklı stiller kullanılır.

## `border-color`- Kenarlık Rengi
`border-color`, kenarlığın rengini belirler.

### Temel Kullanım
```
    .card {
        border-style: solid;
        border-width: 1px;
        border-color: #e5e2da;
    }
```

CSS'te geçerli olan renk biçimleri kenarlıklar için de kullanılabilir.
```
    .box-1 {
        border: 2px solid red;
    }

    .box-2 {
        border: 2px solid #7d8570;
    }

    .box-3 {
        border: 2px solid rgb(125, 133, 112);
    }

    .box-4 {
        border: 2px solid rgba(125, 133, 112, 0.5);
    }
```

### Farklı Kenarlara Farklı Renk
```
    .box {
        border-style: solid;
        border-width: 2px;

        border-color: red green blue orange;
    }
```
Sıralama yine üst, sağ, alt ve sol şeklindedir.

### `currentColor`Kullanımı
currentColor, elementin color özelliğinin hesaplanan değerini temsil eder.
```
    .button {
        color: #7d8570;
        border: 1px solid currentColor;
    }
```
Bu örnekte butonun yazı rengi ile kenarlık rengi aynı olur.
```
    .button:hover {
        color: #26251f;
    }
```

Yazı rengi değiştiğinde `currentColor` kullanan kenarlık da aynı renge uyum sağlar. Bu yöntem özellikle tekrar eden renk talimatlarını azaltmak için yararlıdır.

## border Shorthand
border, kenarlık kalınlığını, stilini ve rengini tek satırda tanımlamak için kullanılır.

### Genel Sözdizimi
`border: width style color;`

Örnek:
```
    .card {
        border: 1px solid #e5e2da;
    }
```

Şema: 
```
    border: 1px solid #e5e2da;
            │   │     │
            │   │     └── Color
            │   └──────── Style
            └──────────── Width
```

Bu üç değerin yazım sırası zorunlu değildir; ancak *width style color* sıralaması okunabilirlik açısından yaygın kullanılır.

### Değerlerin Hepsi Zorunlu Mu?
Hayır.
```
    .box {
        border: solid;
    }
```

Bu kullanım geçerlidir. Kalınlık ve renk, ilgili başlangıç değerlerinden belirlenir. Ancak gerçek projelerde daha öngörülebilir bir sonuç için genellikle üç değer birlikte yazılır.

### Shorthand Kullanırken Dikkat
```
    .box {
        border-color: red;
        border: 2px solid blue;
    }
```
İkinci tanım önceki kenarlık rengi ayarını değiştirir. Ayrıca border shorthand, ilgili kenarlık alt özelliklerini sıfırlayabilir. Bu nedenle aynı element üzerinde hem shorthand hem de uzun özellikler kullanılırken sıralamaya dikkat edilmelidir.

## Yönlere Özel Kenarlıklar
Her zaman elementin dört tarafına da kenarlık uygulamak istemeyebiliriz. Örneğin bir menü öğesinin yalnızca altına çizgi eklemek veya kartın sol kenarını vurgulamak isteyebiliriz.

Bunun için yönlere özel özellikler kullanılır.
|Özellik            |Uygulandığı Kenar      |
|-------------------|-----------------------|
|border-top         |Üst                    |
|border-right       |Sağ                    |
|border-bottom      |Alt                    |
|border-left        |Sol                    |

### Alt Kenarlık
```
    .nav-link {
        border-bottom: 2px solid transparent;
    }

    .nav-link:hover {
        border-bottom-color: #7d8570;
    }
```

Bu örnekte kenarlık için önceden alan ayrılır. Böylece hover sırasında yeni bir kenralık eklenmesinden kaynaklanabilecek boyut değişimi önlenir.

### Sol Kenarlık ile Vurgu
```
    .notice {
        padding: 16px;
        background-color: #f2f0eb;

        border-left: 4px solid #7d8570;
    }
```
Bu kullanım bildirim, açıklama veya bilgi kutularında tercih edilebilir.

### Tek Bir Kenarın Özelliklerini Ayrı Tanımlamak
```
    .box {
        border-bottom-width: 2px;
        border-bottom-style: solid;
        border-bottom-color: #7d8570;
    }
```
Bu üç tanımın kısa karşılığı:
```
    .box {
        border-bottom: 2px solid #7d8570;
    }
```

### Mantıksal Kenarlık Özellikleri
CSS'te fiziksel yönlere ek olarak yazı yönüne uyum sağlayan mantıksal özellikler de vardır.
```
    .notice {
        border-inline-start: 4px solid #7d8570;
    }
```

`border-inline-start`, soldan sağa yazılan yatay metinlerde genellikle sol kenarı ifade eder. Sağdan sola yazılan yatay metinlerde ise sağ kenara karşılık gelir.

Bu özellik çok dilli arayüzlerde daha esnek tasarımlar oluşturmak için kullanılabilir.

## border-radius - Köşeleri Yuvarlatma
border-radius, bir elementin köşelerini yuvarlatmamızı sağlar. En sık kullanılan CSS özelliklerinden biridir.

### Temel Kullanım
```
    .card {
        border: 1px solid #e5e2da;
        border-radius: 12px;
    }
```
Burada kartın dört köşesi de 12px yarıçapla yuvartılır.

### Farklı Değerler
```
    .box-1 {
        border-radius: 0;
    }

    .box-2 {
        border-radius: 8px;
    }

    .box-3 {
        border-radius: 16px;
    }

    .box-4 {
        border-radius: 50%;
    }
```

### Görsel Mantık
```
    border-radius: 0

    ┌──────────────┐
    │              │
    └──────────────┘


    border-radius: 12px

    ╭──────────────╮
    │              │
    ╰──────────────╯
```

Bu çizimler yalnızca temel görünüm farkını temsil eder.

### Dairesel Element Oluşturmak
```
    .avatar {
        width: 80px;
        height: 80px;
        border-radius: 50%;
    }
```

Genişlik ve yükseklik eşitse 50% değeri dairesel bir görünüm oluşturabilir. Ancak genişlik ve yükseklik farklıysa sonuç daire değil, elips olabilir.

### Farklı Köşelere Farklı Değer
```
    .card {
        border-radius: 8px 16px 24px 32px;
    }
```

Sıralama: `Üst sol - Üst sağ - Alt sağ - Alt sol`
Bu sıralama *border-width* gibi kenar özelliklerinden farklıdır; burada kenarlar değil köşeler tanımlanır.

### Köşeleri Ayrı Ayrı Tanımlamak
```
    .card {
        border-top-left-radius: 12px;
        border-top-right-radius: 12px;
        border-bottom-right-radius: 0;
        border-bottom-left-radius: 0;
    }
```
Bu örnekte yalnızca üst köşeler yuvarlatılır.

### Eliptik Köşeler
*border-radius*, iki farklı yarıçap grubuyla da kullanılabilir.

```
    .box {
        border-radius: 30px / 15px;
    }
```

/ işaretinden önceki değer yatay, sonraki değer dikey yarıçapı belirler. Bu yöntem daha özel köşe şekilleri oluşturmak için kullanılabilir.

### border-radius İçeriği Keser mi?
Her zaman değil.
```
    .card {
        border-radius: 16px;
    }
```

Bu tanım, elementin kendi arka plan ve kenarlık görünümünü yuvarlatır. Ancak taşan çocuk içerikleri otomatik olarak kesmek zorunda değildir.

Örneğin kartın içindeki görselin de köşelere uygun biçimde kesilmesi gerekiyorsa:
```
    .card{
        border-radius: 16px;
        overflow: hidden;
    }
```
kullanılabilir.

**Dikkat:** `overflow: hidden`, taşan içerikleri ve bazı görsel efektleri kesebilir. Bu nedenle her kartta otomatik olarak kullanılmamalıdır.

## bordder-image - Görselle Kenarlık Oluşturma
*border-image*, bir elementin kenarlığını düz renkli çizgiler yerine bir görsel veya gradient kullanarak oluşturmayı sağlar.

Temel seviyede en önemli nokta, bu özelliğin normal border kullanımından farklı olarak kenarlık görselini dilimleyip kenarlık bölgesine yerleştirmesidir.

### Temel Örnek
```
    .box{
        border: 8px solid transparent;
        border-image-source: linear-gradient(
            to right,
            #7d8570,
            #cfc6ae
        );
        border-image-slice: 1;
    }
```

Burada gradient, kenarlık görseli olarak kullanılır.

### Yaygın Alt Özellikler
|Özellik                |Görevi                                               |
|-----------------------|-----------------------------------------------------|
|border-image-source    |Kullanılacak görseli veya gradient'i belirler        |
|border-image-slice     |Kaynak görselin nasıl dilimleneceğini belirler       |
|border-image-width     |Kenarlık görselinin çizim genişliğini belirler       |
|border-image-outset    |Görselin kenarlık kutusunun dışına ne kadar taşacağını belirler    |
|border-image-repeat    |Dilimlerin tekrar veya ölçekleme davranışını belirler|

### Shorthand Kullanımı
```
    .box {
        border: 8px solid transparent;
        border-image: linear-gradient(to right, red, blue) 1;
    }
```
Buradaki 1 , border-image-slice değeridir.

### border-image ve border-radius Birlikte Kullanımı
Önemli bir sınırlama vardır:
`border-image, border-radius tarafından normal bir kenarlıkgibi yuvarlatılmaz.`

Yuvarlatılmış gradient kenarlık isteniyorsa alternatif yöntemler kullanılabilir. Örneğin iki arka plan katmanı ile:
```
    .gradient-border {
        border: 2px solid transparent;
        border-radius: 12px;

        background:
            linear-gradient(#ffffff, #ffffff) padding-box,
            linear-gradient(to right, #7d8570, #cfc6ae) border-box;
    }
```

Bu örnekte:
- İlk katman içerik ve padding alanının arka planını oluşturur.
- İkinci katman kenaarlık alanında gradient görünümü sağlar.
- border-radius köşelerin yuvarlatılmasına yardımcı olur.

Bu yöntem, gradient kenarlıklı kartlarda kullanılabilir.

## outline - Dış Çizgi
outline, bir elementin çevresine çizilen ve özellikle klavye odağını göstermek için kullanılan CSS özelliğidir.

Görünüş olarak border ile benzer olabilir, ancak önemli davranış farkları vardır.

### Temel Kullanım
```
    .button {
        outline: 2px solid #7d8570;
    }
```

### outline Shorthand
`outline: width style color;`

Örnek: 
```
    input {
        outline:2px solid $7d8570;
    }
```
outline da şu alt özelliklerle tanımlanabilir:
```
    input {
        outline-width: 2px;
        outline-style: solid;
        outline-color: #7d8570;
    }
```

### border ve outline Arasındaki Fark
|Özellik        |border             |outline                |
|---------------|-------------------|-----------------------|
|Box Model'in bir parçası mı?|Evet  |Hayır  |
|Elementin kutu boyutunu etkiler mi?|Etkileyevilir|Hayır    |
|Ayrı kenarlar tanımlanabilir mi? |Evet     |Normal kullanımda hayır    |
|border-radius ile ilişkisi|Köşeleri yuvarlatabilir |Çizimi tarayıcıya göre değişebilir|
|Yaygın kullanım|Kart, buton, kutu kenarlığı|Klavyr odağı ve vurgu  |

### Box Model Açısından Fark
```
    .box {
        width: 200px;
        padding: 20px;
        border: 4px solid #333;
    }
```

Varsayılan box-sizing: content-box altında border, elementin toplam dış genişliğine dahil edilir.

Ancak:
```
    .box {
        width: 200px;
        padding: 20px;
        outline: 4px solid #333;
    }
```
outline kutu ölçüsüne eklenmez.

Bu nedenle outline eklemek normal yerleşimde komşu elementlerin konumunu değiştirmez.

**Not:** Outline görsel olarak diğer içeriklerin üzerine taşabilir; bu nedenle görünürlük ve kesilme durumları kontrol edilmelidir.

## outline-offset - Dış Çizgi Mesafesi
outline-offset, outline ile elementin kenarlık sınırı arasındaki mesafeyi belirler.

### Temel Kullanım
```
    ".button {
        outline: 2px solid #7d8570;
        outline-offset: 4px;
    }
```
Bu örnekte outline, elementin kenarlığından 4px dışarıda çizilir.
```
    ┌───────────────────────┐
    │       OUTLINE         │
    │   ┌───────────────┐   │
    │   │    BUTTON     │   │
    │   └───────────────┘   │
    └───────────────────────┘
```

Şema gerçek CSS ölçülerini değil, iki çizgi arasındaki mesafe mantığını gösterir.

### Negatif Değer Kullanımı
```
    .button {
        outline: 2px solid #7d8570;
        outline-offset: -4px;
    }
```

Negatif değer, outline'ın içeri doğru konumlanmasını sağlayabilir. Ancak bu kullanımda çizginin içerikle çakışmasına dikkat edilmelidir.

## :focus ve :focus-visible ile Erişilebilirlik
outline özeliiğinin en önemli kullanım alanlarından biri klavye odağıdır.

Kullanıcılar bir web sitesinde yalnızca fareyle gezinmez. Klavye, ekran okuyucu veya farklı yardımcı yeknolojiler de kullanabilir. Örneğin `Tab` tuşuyla bir butona gelindiğinde, hangi elementin odakta olduğunu anlamak gerekir.

### Varsayılan Focus Göstergesi
Tarayıcılar, odaklanabilrn elementlere varsayılan focus göstergesi uygulayabilir.
```
    button:focus {
        outline: 2px solid blue;
    }
```

Bu örnekte buton odaklandığında outline görüntülenir.

### :focus-visible Kullanımı
`:focus-visible`, tarayıcının odak göstergesini gerekli gördüğü durumları hedefler. Özellikle klavyeyle gezinirken focus göstergesinin görünür olmasını sağlamak için kullanışlıdır.

```
    .button:focus-visible {
        outline:3px solid #7d8570;
        outline-offset: 3px;
    }
```

### Gerçek Proje Örneği
```
    .button {
        padding: 12px 20px;
        border: 1px solid #7d8570;
        border-radius: 8px;

        background-color: #7d8570;
        color: #ffffff;

        cursor: pointer;
    }

    .button:hover {
        background-color: #6d7563;
    }

    .button:focus-visible {
        outline: 3px solid #26251f;
        outline-offset: 3px;
    }
```

Bu örnekte:
- Normal durumda butonun kendi kenarlığı vardır.
- Hover durumunda arka plan rengi değişir.
- Klavye odağında ek bir outline görüntülenir.

### Sık Yapılan Erişilebilirlik Hatası
```
    button:focus {
        outline: none;
    }
```
Bu kullanım, alternatif bir odak göstergesi sağlanmadığında klavye kullanıcılarının hangi elementteolduklarını anlamasını zorlaştırır.

Daha doğru yaklaşım:
```
    button:focus-visible {
        outline: 3px solid #26251f;
        outline-offset: 3px;
    }
```

**Temel Kural:** Focus göstergesi kaldırılacaksa, yerine en az onun kadar fark edilebilir bir görsel gösterge sağlanmalıdır.

## box-shadow - Kutu Gölgesi
`box-shadow`, bir elementin kutusunun çevresine veya içine gölge eklememizi sağlar.

Bu özellik özellikle kartlar, butonlar, açılır menüler ve modal pencerelerde kullanılır.

### Temel Kullanım
```
    .card {
        box-shadow: 0 4px 12px rgbs(0,0,0,0.1);
    }
```
Burada kartın altında hafif bir gölge oluştur.

**Sözdizimi:** `box-shadow: offset-x offset-y blur-radius spread-radius color;`

|Değer                              |Görevi                            |
|-----------------------------------|----------------------------------|
|offset-x                           |Gölgenin yatay kaymasını belirler |
|offset-y                           |Gölgenin dikey kaymasını belirler |
|blur-radius                        |Gölgenin bulanıklığını belirler   |
|spread-radius                      |Gölgenin yayılma miktarını belirler|
|color                              |Gölgenin rengini belirler          |
|inset                              |Gölgeyi kutunun içine uygular      |

İlk iki uzunluk değeri zorunludur. Diğer değerler isteğe bağlıdır.

Örnek:
```
    .card {
        box-shadow: 2px 4px 12px 0 rgba(0, 0, 0, 0.15);
    }
```

Şema:
```
    box-shadow: 2px 4px 12px 0 rgba(0,0,0,.15);
                │   │   │    │       │
                │   │   │    │       └── Renk
                │   │   │    └────────── Spread
                │   │   └─────────────── Blur
                │   └─────────────────── Y kayması
                └─────────────────────── X kayması
```

### 1. Yatay ve Dikey Kayma
```
    .box {
        box-shadow: 5px 5px #333;
    }
```
Gölge sağa ve aşağıya kayar. Negatif değerler de kullanılabilir.
```
    .box{
        box-shadow: -5px -5px #333;
    }
```
Bu durumda gölge sola ve yukarıya kayar.

### 2. Bulanıklık
```
    .box{
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
    }
```
16px değeri bulanıklık yarıçapını belirler. Değer büyüdükçe gölge daha yumuşak ve yaygın görünür. Bulanıklık yarıçapı negatif olamaz.

### 3. Yayılma - spread-radius
```
    .box {
        box-shadow: 0 0 0 4px #7d8570;
    }
```
Bu örnekte gölge bulanık değildir; kutunun çevresinde 4px yayılmış bir çizgi gibi görünür.

Negatif spread değeri de kullanılabilir.
```
    .box {
        box-shadow: 0 8px 16px -6px rgba(0, 0, 0, 0.2);
    }
```
Bu kullanım daha kontrollü ve dar bir gölge oluşturabilir.

### 4. İç Gölge - inset
Normalde box-shadow, kutunun dışına uygulanır. *inset* kullanıldığında gölge kutunun içine çizilir.
```
    .input {
        box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.12);
    }
```
Bu teknik içe gömülü bir görünüm oluşturmak için kullanılabilir.

### 5. 5. Birden Fazla Gölge
Bir elemente virgülle ayrılmış birden fazla gölge uygulanabilir.
``` 
    .card {
        box-shadow:
            0 2px 4px rgba(0, 0, 0, 0.08),
            0 12px 24px rgba(0, 0, 0, 0.12);
    }
```
Bu örnekte iki gölge katmanı birlikte kullanılır. İlk gölge daha yakın ve hafif, ikinci gölge daha geniştir.

**Önemli:** Birden fazla gölge tanımlandığında ilk yazılan gölge, diğer gölgelerin üzerinde çizilir.

## box-shadow ve text-shadow Farkı
Önceki bölümlerde *text-shadow* özelliğini tipografi kapsamında incelemiştik. İki özellik arasındaki temel fark, uygulandıkları alandır.

|Özellik                    |Etki                               |
|---------------------------|-----------------------------------|
|box-shadow                 |Elementin kutusuna gölge uygular   |
|text-shadow                |Metin karakterlerine gölge uygular |

**box-shadow**
```
    .card {
        box-shadow: 0 4px 12px rgba(0,0,0,0.5);
    }
```

**text-shadow**
```
    .title {
        text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.3);
    }
```

text shadow, kutu kenarlığını değil metnin görünümünü etkiler.

### box-shadow ve filter: dropshadow() Farkı
```
    .image {
        filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
    }
```

Bu iki özellik aynı sonucu üretmek zorunda değildir.

- box-shadow, elementin kutu şeklini esas alır.
- drop-shadow(), filtrelenen görüntünün saydamlık sınırlarına göre gölge oluşturabilir.

Örneğin saydam arka planlı bir PNG görselinde drop-shadow() nesnenin görünür şekline daha uygun bir gölge oluşturabilir.

## Border, Outline ve Shadow Karşılaştırması
Bu üç özellik birbirine benzer görsel sonuçlar oluşturabilir, ancak kullanım amaçları farklıdır.

|Özellik            |border            |outline            |box-shadow             |
|-------------------|------------------|-------------------|-----------------------|
|Temel amaç       |Kenarlık oluşturma|Dış çizgi ve focus göstergesi|Gölge oluşturmak|
|Box Model boyutunu etkiler mi?|Etkileyebilir|Hayır|Hayır|
|Farklı kenarlar tanımlanabilir mi? |Evet|Hayır|Doğrudan hayır  |
|Bulanıklık destekler mi?|Hayır |Hayır  |Evet   |
|İç gölge oluşturabilir mi?  |Hayır      |Hayır      |Evet       |
|Focus göstergesi için uygun mu?    |Kullanılabilir     |Özellikle uygundur|Alternatid olarak kullanılabilir    |

### Hangi Durumda Hangisini Kullanmalıyız?
***Border:*** Kartın, input'un veya butonun kalıcı kenarlığını oluşturmak için.
***Outline:*** Özellikle klavye odağını göstermek için.
***Box-shadow:*** Kartı arka plandan ayırmak, derinlik oluşturmak veya dekoratif vurgu yapmak için.

## GERÇEK PROJE ÖRNEKLERİ
### 1. Ürün Kartı
Bir e-ticaret sitesinde ürün kartı tasarladığımızı düşünelim.

HTML:
```
    <article class="product-card">
        <img src="product.jpg" alt="Altın renkli bileklik">

        <div class="product-card__content">
            <h3>Minimal Bileklik</h3>
            <p>1.250 TL</p>
            <button type="button">Sepete Ekle</button>
        </div>
    </article>
```

CSS:
```
    .product-card {
        overflow: hidden;
        background-color: #ffffff;

        border: 1px solid #e5e2da;
        border-radius: 12px;

        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    }

    .product-card img {
        display: block;
        width: 100%;
        height: 220px;
        object-fit: cover;
    }

    .product-card__content {
        padding: 20px;
    }

    .product-card__content button {
        padding: 12px 16px;

        border: 1px solid #7d8570;
        border-radius: 8px;

        background-color: #7d8570;
        color: #ffffff;
        cursor: pointer;
    }

    .product-card__content button:focus-visible {
        outline: 3px solid #26251f;
        outline-offset: 3px;
    }
```

Bu örnekte:
- *border*, kartın sınırını belirler.
- *border-radius*, köşeleri yuvarlatır.
- *box-shadow*, hafif bir derinlik oluşturur.
- *outline*, butonun klavye odağını gösterir.

**Not:** Kartta *overflow: hidden* kullanıldığı için, kartın sınırları dışına taşan çocuk element efektleri kesilebilir. Özelliklr focus göstergeleri bu açıdan test edilmelidir.

### 2. Form Alanı
HTML:
```
    <label for="email">E-posta</label>
    <input
        id="email"
        class="form-input"
        type="email"
        placeholder="ornek@email.com"
    >
```

CSS:
```
    .form-input {
        width: 100%;
        padding: 12px 16px;

        border: 1px solid #cfc6ae;
        border-radius: 8px;

        background-color: #ffffff;
        color: #26251f;
    }

    .form-input:focus-visible {
        border-color: #7d8570;
        outline: 3px solid #7d8570;
        outline-offset: 2px;
    }
```
Burada form alanı odaklandığında kenarlık ve outline birlikte kullanılabilir.

### 3. Hover Efektli Kart
CSS:
```
    .card {
        padding: 24px;

        border: 1px solid #e5e2da;
        border-radius: 12px;

        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);

        transition:
            border-color 0.2s ease,
            box-shadow 0.2s ease;
    }

    .card:hover {
        border-color: #7d8570;

        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
    }
```
Bu örnekte kullanıcı kartın üzerine geldiğinde kenarlık rengi ve gölge değişir. *transition* özelliğini ilerleyen derslerde ayrıntılı inceleyeceğiz.

### 4. Bildirim Kutusu
HTML:
```
    <div class="notice">
        <strong>Bilgilendirme</strong>
        <p>Siparişiniz başarıyla oluşturuldu.</p>
    </div>
```

CSS:
```
    .notice {
        padding: 16px 20px;

        background-color: #f2f0eb;
        border-inline-start: 4px solid #7d8570;
        border-radius: 8px;
    }
```

Bu örnekte kenarlık, bildirim kutusunun görsel olarak vurgulanmasını sağlar.

## SIK YAPILAN HATALAR
### 1. border-style Tanımlamamak
```
    .box {
        border-width: 2px;
        border-color: red;
    }
```

Bu kullanımda border-style varsayılan olarak none olduğu için kenarlık görünmeyebilir. 

Doğru kullanım:
```
    .box {
        border: 2px solid red;
    }
```

### 2. border ile outline Özelliklerini Aynı Sanmak
border kutu boyutunu etkileyebilirken outline normal yerleşim ölçülerini değiştirmez.

Bu nedenle özellikle focus göstergelerinde outline tercih edilebilir.

### 3. Focus Göstergesini Tamamen Kaldırmak
```
    input:focus {
        outline:none;
    }
```
Alternatif bir gösterge yoksa erişilebilirlik açısından sorun oluşturulabilir.

Daha uygun kullanım:
```
    input:focus-visible {
        outline: 2px solid #26251f;
        outline-offset: 2px;
    }
```

### 4. border-radius: 50% Her Zaman Daire Oluşturur Sanmak
```
    .avatar {
        width: 160px;
        height: 80px;
        border-radius: 50%;
    }
```
Bu element daire değil, elips biçiminde görünebilir. Dairesel bir görünüm için genişlik ve yükseklik eşit olmalıdır.

### 5. Gölgeyi Gereğinden Fazla Kullanmak
```
    .card{
        box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    }
```

Bu değerler çok güçlü bir gölge oluşturabilir. Gölge miktarı tasarımın amacı ve görsel hiyerarşisine göre seçilmelidir.

### 6. box-shadow Elementin Boyutunu Büyütür Sanmak
```
    .card {
        box-shadow: 0 0 0 6px red;
    }
```
Gölge görsel olarak kutunun dışına yayılabilir, ancak normal yerleşimde kutunun boyutunu artırmaz.

### 7. border-image ile Yuvarlatılmış Köşe Beklemek
```
    .card {
        border: 4px solid transparent;
        border-radius: 12px;
        border-image: linear-gradient(red, blue) 1;
    }
```
Bu kullanım, beklenen yuvarlatılmış gradient kenarlığı oluşturmayabilir. Böyle durumlarda katmanlı arka plan yaklaşımı daha uygun olabilir.

### 8. overflow: hidden ile Focus Çizgisini Kesmek
Bir elementin dışına taşan outline veya gölge, üst kapsayıcının *overflow:hidden* ayarı nedeiyle kesilebilir.

Bu nedenle özellikle kart içindeki buton ve bağlantıların focus durumları kontrol edilmelidir.

## Kısaca Özet
CSS'te kenarlıklar, dış çizgiler ve gölgeler elementlerin görsel sınırlarını ve arayüzdeki vurgularını kontrol etmemizi sağlar.

### Kenarlık Özellikleri
|Özellik                            |Görevi                             |
|-----------------------------------|-----------------------------------|
|border-width                       |Kenarlık kalınlığı                 |
|border-style                       |Kenarlık stili                     |
|border-color                       |Kenarlık rengi                     |
|border                             |Kenarlık shorthand                 |
|border-top                         |Üst kenarlık                       |
|border-right                       |Sağ kenarlık                       |
|border-bottom                      |Alt kenarlık                       |
|border-left                        |Sol kenarlık                       |
|border-radius                      |Köşe yuvarlatms                    |
|border-image                       |Görsel veya gradient kenarlık      |

### Outline Özellikleri
|Özellik                            |Görevi                             |
|-----------------------------------|-----------------------------------|
|outline-width                      |Dış çizgi kalınlığı                |
|outline-style                      |Dış çizgi stili                    |
|outline-color                      |Dış çizgi rengi                    |
|outline                            |Shorthand                          |
|outline-offset                     |Dış çizginin kenarlığa uzaklığı    |

### Shadow Özellikleri
|Özellik                            |Görevi                                 |
|-----------------------------------|---------------------------------------|
|box-shadow                         |Kutu gölgesi                           |
|text-shadow                        |Metin gölgesi                          |
|filter: drop-shadow()              |Görüntünün görünür şekline göre gölge  |

### En Sık Kullanılan CSS Desenleri
- Standart kart kenarlığı:
```
    .card {
        border: 1px solid #e5e2da;
        border-radius: 12px;
    }
```

- Hafif kart gölgesi:
```
    .card {
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
    }
```

- Klavye odağı:
```
    .button:focus-visible {
        outline: 3px solid #26251f;
        outline-offset: 3px;
    }
```

- Gradient kenarlık:
```
    .card {
        border: 2px solid transparent;
        border-radius: 12px;

        background:
            linear-gradient(white, white) padding-box,
            linear-gradient(to right, #7d8570, #cfc6ae) border-box;
    }
```

## Genel Mantık Şeması
```
    CSS BORDERS, OUTLINE & SHADOWS
    │
    ├── BORDER
    │   ├── border-width
    │   ├── border-style
    │   ├── border-color
    │   ├── border (shorthand)
    │   ├── Yönlere özel kenarlıklar
    │   ├── border-radius
    │   └── border-image
    │
    ├── OUTLINE
    │   ├── outline-width
    │   ├── outline-style
    │   ├── outline-color
    │   ├── outline-offset
    │   └── :focus-visible
    │
    └── SHADOW
        ├── box-shadow
        │   ├── X / Y kayması
        │   ├── Blur
        │   ├── Spread
        │   ├── Color
        │   └── Inset
        │
        ├── Çoklu gölgeler
        ├── text-shadow
        └── drop-shadow()
```