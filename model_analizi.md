# GÖREV 2 – Yapay Zekâ Model Analizi

## 1. Model Tahminlerinin Değerlendirilmesi

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

Doğru tahminler: 1, 3 ve 5.

Yanlış tahminler: 2, 4 ve 6.

## 2. Accuracy (Doğruluk Oranı) Hesaplama

Accuracy, modelin yaptığı doğru tahminlerin toplam tahmin sayısına oranıdır.

Formül:

Accuracy = Doğru Tahmin Sayısı / Toplam Tahmin Sayısı

Accuracy = 3 / 6

Accuracy = 0,50

**Accuracy = %50**

## 3. Laboratuvar (L) Sınıfı İçin Precision Hesaplama

Precision, modelin Laboratuvar olarak tahmin ettiği örneklerin ne kadarının gerçekten Laboratuvar olduğunu gösterir.

Laboratuvar (L) olarak tahmin edilen örnekler:

- Örnek 4: Gerçek K, tahmin L. Yanlış tahmin.
- Örnek 5: Gerçek L, tahmin L. Doğru tahmin.

Doğru pozitif (TP) = 1

Yanlış pozitif (FP) = 1

Formül:

Precision = TP / (TP + FP)

Precision = 1 / (1 + 1)

Precision = 1 / 2

**Precision = %50**

## 4. İnsan Kontrolüne Gönderilecek Örnekler

Sistemde güven skoru %80 ve üzerinde olan tahminler otomatik kabul edilmektedir.

%80 altında kalan tahminler insan kontrolüne gönderilir.

İnsan kontrolüne gönderilecek örnekler:

- Örnek 4: %55
- Örnek 6: %52

Bu iki örnek insan kontrolüne gönderilmelidir.

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Örnek 2'de gerçek sınıf L olmasına rağmen model K tahmini yapmıştır.

Modelin güven skoru %84'tür.

Bu durum, modelin yüksek güven skoruna sahip olmasına rağmen yanlış tahmin yapabileceğini göstermektedir.

## 6. Yüksek Güven Skoru Her Zaman Doğru Sonuç Anlamına Gelir mi?

Hayır. Güven skoru modelin tahminine ne kadar güvendiğini gösterir ancak tahminin kesinlikle doğru olduğunu garanti etmez.

Model eksik, bulanık veya birbirine benzeyen görüntüler nedeniyle yanlış sınıflandırma yapabilir.

Bu nedenle özellikle kampüs yönlendirme sistemlerinde yalnızca güven skoruna dayanarak karar verilmemelidir.
