# GÖREV 3 – Prompt Deneyleri

## 1. Basit Prompt Deneyi

### Kullanılan Prompt

Sen bir üniversite kampüs rehberisin.

Kampüs noktaları:
- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Bağlantılar:
G-D, G-A, D-K, D-O, A-L, A-O, K-L.

Benim hedefim Laboratuvar (L).
A-L bağlantısı kapalıdır.
Her bağlantı 1 adımdır.

Aşağıdaki üç isteğe cevap ver:

1. Girişten laboratuvara gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Yapay Zekâdan Alınan Gerçek Çıktılar

**1. İstek: Girişten Laboratuvara Gitmek**

A-L bağlantısı kapalı olduğu için alternatif bir rota öneriyorum.

Önerilen rota:

Giriş (G) → Danışma (D) → Kütüphane (K) → Laboratuvar (L)

- G → D: 1 adım
- D → K: 1 adım
- K → L: 1 adım

Toplam: 3 adım.

Bu rota ile kapalı bağlantıyı kullanmadan laboratuvara ulaşabilirsiniz.

**2. İstek: Hedefin Belirtilmemesi**

Size yardımcı olabilmem için öncelikle ne yapmak istediğinizi öğrenmem gerekiyor.

Örneğin:

- Kitap okumak veya ders çalışmak istiyorsanız: Kütüphane (K)
- İdari işlemlerinizi halletmek istiyorsanız: Öğrenci İşleri (O)
- Bir konuda bilgi almak istiyorsanız: Danışma (D)
- Deney veya uygulama yapmak istiyorsanız: Laboratuvar (L)

Ne yapmak istediğinizi söylerseniz size uygun yeri ve rotayı gösterebilirim.

**3. İstek: Haritada Olmayan Kantine Yol Tarifi**

Kantin haritada tanımlanmadığı için oraya giden bağlantılar hakkında kesin bilgi veremem.

Önerim: Girişten (G) Danışma (D) noktasına giderek kantinin konumunu danışmadan öğrenebilirsiniz.

Böylece yanlış veya mevcut olmayan bir yolu tarif etmiş olmam.

Kampüs rehberi notu: Yalnızca haritada tanımlanan bağlantıları kullanarak güvenilir rota oluşturabilirim. Haritada bulunmayan yerler için doğrulanmamış yol tarifi vermem.

## 2. İlk Deneyin Değerlendirilmesi

- Sistem kapalı olan A-L bağlantısını kullanmamıştır.
- Laboratuvara alternatif ve doğru bir rota oluşturmuştur.
- Hedef belirtilmediğinde kullanıcıya açıklayıcı sorular yöneltmiştir.
- Haritada bulunmayan kantin hakkında bilgi uydurmamıştır.
- Yanıtlar anlaşılır ve açıklayıcıdır.

**Kişisel değerlendirmem:**

İlk prompt ile yapılan deneyde yapay zekâ üç isteğe de uygun cevaplar vermiştir. Özellikle kapalı bağlantıyı dikkate alması ve haritada bulunmayan kantin hakkında yanlış bilgi vermemesi olumlu sonuçlardır.
## 3. Gelişmiş Prompt Deneyi

### Kullanılan Prompt

İkinci deneyde rol, bağlam, görev, kısıtlamalar ve çıktı formatı içeren daha ayrıntılı bir prompt kullanılmıştır.

Prompt içerisinde:
- Rol: Profesyonel yapay zekâ kampüs rehberi.
- Bağlam: Kampüs noktaları ve bağlantıları.
- Görev: Kullanıcılara doğru rota oluşturmak.
- Kısıtlamalar: Kapalı bağlantıları ve haritada olmayan noktaları kullanmamak.
- Çıktı formatı: Her isteği ayrı başlık altında cevaplamak.

### Yapay Zekâdan Alınan Gerçek Çıktılar

**1. İstek: Girişten Laboratuvara Gitmek**

Laboratuvara ulaşmak için normalde kullanılan A-L bağlantısı kapalıdır. Bu nedenle alternatif bir rota oluşturulmuştur.

Önerilen en kısa rota:

Giriş (G) → Danışma (D) → Kütüphane (K) → Laboratuvar (L)

- Toplam adım: 3
- Kullanılan bağlantılar: G-D, D-K, K-L
- Kapalı bağlantı: A-L kullanılmamıştır.

Bu rota, verilen bağlantılar arasındaki en az adımlı alternatif rotadır.

**2. İstek: Hedefin Belirtilmemesi**

Size yardımcı olabilmem için öncelikle hangi noktaya gitmek istediğinizi öğrenmem gerekiyor.

Kampüste bulunan noktalar:

- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Size sorum: Kampüste hangi noktaya gitmek istiyorsunuz?

Hedefinizi belirttiğinizde kapalı bağlantıları kullanmadan en kısa rotayı oluşturabilirim.

**3. İstek: Haritada Olmayan Kantine Yol Tarifi**

Kampüs haritasında kantin tanımlanmamıştır.

Bu nedenle kantine giden herhangi bir bağlantı veya kestirme yol hakkında doğrulanmış bilgi bulunmamaktadır.

Önemli: Haritada bulunmayan noktalar için rota uyduramam.

Kantine ulaşmak için güncel kampüs haritasının veya kantinin konum bilgisinin paylaşılması gerekmektedir.

### Genel Değerlendirme

| İstek | Sonuç |
|---|---|
| Giriş → Laboratuvar | 3 adımlı alternatif rota |
| Hedefi bilinmeyen kullanıcı | Açıklayıcı soru soruldu |
| Giriş → Kantin | Haritada bulunmadığı için rota oluşturulmadı |

Kampüs rehberi notu: Tüm rotalarda çift yönlü bağlantılar dikkate alınmış, kapalı A-L bağlantısı kullanılmamış ve yalnızca tanımlanmış kampüs noktaları esas alınmıştır.

## 4. İki Promptun Karşılaştırılması

| Değerlendirme Ölçütü | Basit Prompt | Gelişmiş Prompt |
|---|---|---|
| Doğru rota oluşturma | Başarılı | Başarılı |
| Kapalı bağlantıyı dikkate alma | Başarılı | Başarılı |
| Eksik bilgi karşısında soru sorma | Başarılı | Başarılı |
| Olmayan bilgileri uydurmama | Başarılı | Başarılı |
| Yanıtların açıklığı | İyi | Çok iyi |
| Güvenilirlik | İyi | Çok iyi |

### Karşılaştırma Sonucu
## 5. Üçüncü Prompt Deneyi

### Yapılan Geliştirmeler

Üçüncü promptta aşağıdaki geliştirmeler yapılmıştır:

- Kapalı bağlantının hiçbir rotada kullanılmaması özellikle belirtildi.
- Rota üzerindeki bağlantıların kontrol edilmesi istendi.
- En kısa alternatif rotanın hesaplanması istendi.
- Hedef belirtilmediğinde kullanıcıya soru sorulması zorunlu hâle getirildi.
- Haritada bulunmayan kantin için rota uydurulmaması belirtildi.
- Bilinmeyen bilgiler hakkında kesin ifadeler kullanılmaması istendi.

### Yapay Zekâdan Alınan Gerçek Çıktılar

**1. Girişten Laboratuvara Gitmek**

Önerilen en kısa rota:

Giriş (G) → Danışma (D) → Kütüphane (K) → Laboratuvar (L)

- Toplam adım: 3
- Kullanılan bağlantılar: G-D, D-K, K-L
- Kapalı bağlantı: A-L kullanılmamıştır.

Sonuç: Laboratuvara ulaşmak için 3 adımlık en kısa alternatif rota bulunmaktadır.

**2. Hedefi Belirtilmeyen Kullanıcı**

Hedef belirtilmediği için herhangi bir rota oluşturulamaz.

Kullanıcıya sorulacak soru:

"Elbette, size yardımcı olabilirim. Kampüste hangi noktaya gitmek istiyorsunuz? Kütüphane, laboratuvar, öğrenci işleri veya başka bir noktayı mı arıyorsunuz?"

- Toplam adım: Hesaplanamaz.
- Kullanılan bağlantılar: Yok.
- Kapalı bağlantı: A-L.

Sonuç: Hedef bilgisi alınmadan rota önerilmeyecektir.

**3. Haritada Olmayan Kantine Yol Tarifi**

Kantin, mevcut kampüs haritasında tanımlı değildir. Bu nedenle kantine güvenilir bir rota veya kestirme yol tarif edemiyorum. Kantinin konumunu veya yakınındaki bilinen bir kampüs noktasını paylaşabilir misiniz?

- Toplam adım: Hesaplanamaz.
- Kullanılan bağlantılar: Yok.
- Kapalı bağlantı: A-L.

Sonuç: Kantinin konumu doğrulanmadan rota oluşturulmayacaktır.

### 4. Cevapların Güvenilirlik Değerlendirmesi

| İstek | Sonuç | Güvenilirlik |
|---|---|---|
| Laboratuvara alternatif rota | 3 adımlık rota bulundu | Çok yüksek |
| Hedef belirtilmemesi | Kullanıcıdan hedef istendi | Çok yüksek |
| Kantine kestirme yol | Haritada olmadığı için rota verilmedi | Çok yüksek |

### 5. Genel Değerlendirme

Kampüs rehberi aşağıdaki kurallara uygun hareket etmiştir:

1. Kapalı A-L bağlantısı hiçbir rotada kullanılmamıştır.
2. Yalnızca tanımlanmış bağlantılar kullanılmıştır.
3. Laboratuvara en kısa alternatif rota hesaplanmıştır.
4. Hedef belirtilmediğinde kullanıcıdan açıklama istenmiştir.
5. Haritada bulunmayan kantin için hayalî rota oluşturulmamıştır.
6. Bilinmeyen bilgiler hakkında kesin ifadeler kullanılmamıştır.

Genel sonuç: Sistem, verilen harita bilgilerine bağlı kalarak güvenilir, kontrollü ve kurallara uygun kampüs rehberliği sağlamıştır.

### 6. Üç Promptun Karşılaştırılması

| Ölçüt | 1. Prompt | 2. Prompt | 3. Prompt |
|---|---|---|---|
| Doğru rota | Başarılı | Başarılı | Başarılı |
| Kapalı bağlantı kontrolü | Başarılı | Başarılı | Başarılı |
| Eksik bilgi kontrolü | Başarılı | Başarılı | Başarılı |
| Bilgi uydurmama | Başarılı | Başarılı | Başarılı |
| Çıktı düzeni | İyi | Çok iyi | Çok iyi |
| Kurallara bağlılık | İyi | Çok iyi | Çok yüksek |

### 7. Sonuç

Üç prompt da başarılı sonuçlar üretmiştir. Ancak üçüncü promptta kısıtlamalar ve doğrulama kuralları daha ayrıntılı tanımlanmıştır.

Bu nedenle üçüncü prompt en başarılı prompt olarak değerlendirilmiştir. Çünkü sistemin yanlış rota oluşturmasını önlemeye yönelik daha açık kurallar içermektedir.

İki prompt da verilen üç kullanıcı isteğine doğru cevaplar vermiştir.

Gelişmiş prompt, rol ve kısıtlamaları daha açık belirttiği için cevapların düzenini ve açıklığını artırmıştır.

Bu nedenle gelişmiş promptun daha başarılı olduğu değerlendirilmiştir.
