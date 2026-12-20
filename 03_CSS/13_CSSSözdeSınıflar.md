# CSS Pseudo Classes (Sözde Sınıflar)
Css Pseudo Classes (Sözde Sınıflar), HTML elementlerini belirli bir durum, konum veya koşula göre seçmemizi sağlayan özel CSS seçicileridir.

Örneğin bir butonun üzerine gelindiğinde rengini değiştirmek, bir form alanı odaklandığında kenarlığını vurgulamak veya bir listenin ilk elemanına stil uygulamak için pseudo class kullanılabilir.

Bu işlemler için her zaman Javascript kullanmak veya HTML elementlerine ek class tanımlamak gerekmez.
```
    button:hover {
        background-color: #26251f;
        color: white;
    }
```
Bu örnekte CSS kuralı, kullanıcı butonun üzerine geldiğinde uygulanır.

## Pseudo Class Nedir?
Pseudo class, bir seçiciye eklenerek elementin belirli bir koşulu karşılayıp karşılamadığını kontrol eder.

### Genel Sözdizimi
```
    selector:pseudo-class {
        property: value;
    }
```

Örnek:
```
    a:hover {
        color:red;
    }
```

```
    a:hover
    │   │
    │   └── Pseudo class
    └────── HTML element seçicisi
```
Pseudo class'lar tek iki nokta (:) ile yazılır.

### Class ve Pseudo Class Arasındaki Fark
Normal bir class, HTML içerisinde açıkça tanımlanır.

```
    <button class="active">Kaydet</button>

    ---

    .active{
        background-color: green;
    }
```
Pseudo class ise tarayıcı tarafından belirli koşullara göre eşleştirilir.
```
    button:active {
        background-color: green;
    }
```
Burada :active, butonun etkinleştirilmekte olduğu durumu ifade eder. HTML içerisinde active adında bir class bulunması gerekmez.

|Özellik                    |Class                  |Pseudo Class                   |
|---------------------------|-----------------------|-------------------------------|
|Sözdizimi                  |.active                |:active                        |
|HTML'de tanımlanması gerekir mi?   |Evet           |Hayır                          |
|Belirli bir koşula göre çalışır mı?|Uygulamaya bağlıdır    |Evet                   |
|Tarayıcı tarafından otomatik eşleştirilir mi?|Class adına göre     |Durum veya koşula göre |

## Pseudo Class Türleri
Pseudo class'lar kullanım amaçlarına göre farklı gruplarda incelenebilir.

|Kategori                               |Örnekler                                   |
|---------------------------------------|-------------------------------------------|
|Kullanıcı etkileşimi                   |:hover, :active, :focus                 | 
|Odak yönetimi                          |:focus-visible, :focus-within              |
|Bağlantı durumları                     |:link, :visited                            |
|Form durumları                         |:checked, :disabled, :required             |
|Form doğrulama                         |:valid, :invalid, :user-invalid            |
|Yapısal seçiciler                      |:first-child, :nth-child()                 |
|Element türüne göre seçim              |:first-of-type, :nth-of-type()             |
|Mantıksal seçiciler                    |:not(), :is(), :where()                    |
|İlişkisel seçiciler                    |:has()                                     |
|Diğer seçiciler                        |:root, :empty, :target, :lang()            |

Bu gruplandırma, pseudo class'ların hangi amaçlarla kullanıldığını anlamayı kolaylaştırır.

## Kullanıcı Etkileşimine Bağlı Pseudo Class'lar
### 1. :hover
Kullanıcının işaretçisi bir elementin üzerindeyken eşleşir.
```
    .button {
        background-color: #6d7563;
        color: white;
    }

    .button:hover {
        background-color: #26251f;
    }
``` 

Yaygın kullanım alanları:
- Buton renklerini değiştirmek
- Menü bağlantılarını vurgulamak
- Kartlara görsel efekt eklemek
- Görsellerin görünümünü değiştirmek

```
    .card:hover {
        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
    }
```

**Erişilebilirlik Notu:** Dokunmatik cihazlarda hover davranışı masaüstü cihazlarda aynı olmayabilir. Önemli içerikler ve işlevler yalnızca hover durumuna bağlı olmamalıdır.

Hover destekleyen birincil giriş mekanizmalarını hedeflemek için:
```
    @media (hover: hover) {
        .card:hover {
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
        }
    }
```
Media query konusunu ilerleyen bölümlerde ayrıntılı inceleyeceğiz.

### 2. :active
Bir elementin kullanıcı tarafından etkinleştirilmekte olduğu durumu temsil eder. Örneğin bir butona fareyle basıldığı anda uygulanabilir.

```
    button:active {
        background-color: #333333;
    }
```
`:active`, tıklama tamamlandıktan sonra kalıcı olarak devam eden bir durum değildir.

```
    .button:active {
        transform: scale(0.97);
    }
```

Bu örnekte butona basılırken hafif bir küçülme efekti oluşturulur.

***:hover ve :active Farkı***
|Pseudo Class                       |Eşleştiği durum                            |
|-----------------------------------|-------------------------------------------|
|:hover                             |İşaretçi elementin üzerindeyken            |
|:active                            |Element etkinleştirilmekteyken             |

```
    NORMAL → HOVER → ACTIVE
                    │
                    └── Butona basılma anı
```

## Focus ve Odak Yönetimi
Odak (focus), kullanıcının o anda hangi elementle etkileşim kurabileceğini belirten durumdur.

Örneğin bir form alanına tıklamak veya klavyedeki Tab tuşuyla bir butona ulaşmak, elementin odaklanmasını sağlayabilir.

### 1. :focus
Bir element odaklandığında eşleşir.
```
    <label for="email">E-posta</label>
    <input id="email" type="email">

    input {
        border: 1px solid #cccccc;
    }

    input:focus {
        border-color: #6d7563;
        outline: 2px solid #6d7563;
        outline-offset: 2px;
    }
```

Bu örnekte kullanıcı input alanına odaklandığında kenarlık ve dış çizgi değişir.

### 2. :focus-visible
Element odaklandığında ve tarayıcı bir odak göstergesinin gerekli olduğuna karar verdiğinde eşleşir.

```
    button:focus-visible {
        outline: 3px solid #26251f;
        outline-offset: 3px;
    }
```

Özellikle klavyeyle gezinme sırasında görünür odak göstergeleri oluşturmak için kullanılır. Ancak `:focus-visible` yalnızca klavye kullanımına özgü değildir. Örneğin metin giriş alanları fareyle odaklandığında da eşleşebilir.

**:focus ve :focus-visible Farkı**

|Durum                              |:focus             |:focus-visible         |
|-----------------------------------|-------------------|-----------------------|
|Elemenent odaklandığında           |Eşleşir            |Koşula bağlı           |
|Klavyeyle butona odaklanıldığında  |Eşleşir            |Genellikle eşleşir     |
|Fareyle butona odaklanıldığında    |Eşleşir            |Genellikle eşleşmez    |
|Metin alanına odaklanıldığında     |Eşleşir            |Genellikle eşleşir     |

### 3. :focus-within
Bir elementin kendisi veya içerisindeli bir alt element odaklandığında eşleşir.
```
    <div class="form-group">
        <label for="username">Kullanıcı Adı</label>
        <input id="username" type="text">
    </div>

    .form-group {
        padding: 16px;
        border: 1px solid #cccccc;
        border-radius: 8px;
    }

    .form-group:focus-within {
        border-color: #6d7563;
        background-color: #f2f0eb;
    }
```
Input odaklandığında yalnızca input değil, onu kapsayan `.from-group` elementi de stil alır.

```
    .form-group       ← :focus-within
    │
    ├── label
    │
    └── input        ← :focus
```

Bu özellik özellikle arama kutularında, form gruplarında ve navigasyon bileşenlerinde kullanışlıdır.

## Bağlantı Durumları
CSS, bağlantıları ziyaret edilme ve etkileşim durumlarına göre seçilebilir.

### 1. :link
Henüz ziyaret edilmemiş bağlantıları seçer. Genellikle `href` attribute'una sahip bağlantı elementlerinde kullanılır.
```
    a:link {
        color:blue;
    }
```

### 2. :visited
Daha önce ziyaret edilmiş bağlantıları seçer.
```
    a:visited {
        color: purple;
    }
```

Tarayıcılar ve kullanıcıları gezinme geçmişini korumak amacıyla `:visited`üzerinden değiştirilebilecek CSS özelliklerini sınırlandırır. Örneğin bağlantı rengi değiştirilebilir; ancak *display, width* veya *opacity* gibi özelliklerle ziyaret durumuna bağlı farklı davranışlar oluşturulamaz.

### 3. LVHA Sıralaması
Bağlantı durumları birlikte tanımlanırken yaygın olarak LVHA sıralaması kullanılır.
```,
    a:link {
        color: blue;
    }

    a:visited {
        color: purple;
    }

    a:hover {
        color: green;
    }

    a:active {
        color: red;
    }
```

```
    L → Link
    V → Visited
    H → Hover
    A → Active
```

Bu sıralama, aynı specificity değerine sahip kuralların birbirini istenmeyen şekilde ezmesini önlemeye yardımcı olur.

Klavye odağı da ayrıca tanımlanmalıdır.
```
    a:focus-visible {
        outline: 2px solid currentColor;
        outline-offset: 4px;
    }
```

## Form Durumlarına Bağlı Pseudo Class'lar
Form elementleri, HTML attribute'larına ve kullanıcı etkileşimlerine göre farklı durumlarda bulunabilir.

CSS bu durumları JavaScript kullanmadan seçmemizi sağlar.

### 1. :disabled
Devre dışı bırakılmış form elementlerini seçer.
```
    <button type="submit" disabled>
        Kaydet
    </button>

    button:disabled {
        background-color: #e5e2da;
        color: #666666;
        cursor: not-allowed;
    }
```

**Önemli:** CSS ile bir butona gri renk vermek veya `cursor: not-allowed` uygulamak, butonu gerçekten devre dışı bırakmaz.

Gerçek devre dışı bırakma işlemi uygun HTML elementlerinde disabled attribute'u ile sağlanır.

### 2. :enabled