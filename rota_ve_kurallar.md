# GÖREV 1 – Rota ve Karar Kuralları

## 1. Senaryo Bilgileri

- Öğrenci grubu: Tek
- Başlangıç noktası: Giriş (G)
- Hedef nokta: Laboratuvar (L)
- Kapalı bağlantı: Asansör – Laboratuvar (A–L)
- Bağlantı maliyeti: 1 adım

## 2. Tüm Bağlantılar Açıkken En Kısa Rota

G → A → L

- Giriş – Asansör
- Asansör – Laboratuvar

Toplam adım sayısı: **2**

## 3. Kapalı Bağlantı Dikkate Alındığında Alternatif Rota

A–L bağlantısı kapalı olduğundan bu bağlantı kullanılmamıştır.

G → D → K → L

- Giriş – Danışma
- Danışma – Kütüphane
- Kütüphane – Laboratuvar

Toplam adım sayısı: **3**

## 4. BFS ve DFS Algoritmalarının Karşılaştırılması

**BFS (Breadth First Search):**

- Genişlik öncelikli arama algoritmasıdır.
- Düğümleri seviye seviye inceler.
- Bağlantı maliyetleri eşit olduğunda en kısa yolu bulur.
- Bu problemde en uygun algoritmadır.

**DFS (Depth First Search):**

- Derinlik öncelikli arama algoritmasıdır.
- Bir yol üzerinde mümkün olduğunca derine ilerler.
- En kısa yolu garanti etmez.
- Alternatif yolları incelemek için kullanılabilir.

**Sonuç:**

Bu problemde BFS algoritması tercih edilmiştir. Çünkü bütün bağlantıların maliyeti 1 adımdır ve BFS en az adımlı rotayı garanti eder.

## 5. IF–THEN Karar Kuralları

**Kural 1: Bağlantının Kapalı Olması**

IF A–L bağlantısı kapalıysa

THEN sistem bu bağlantıyı kullanmamalı ve G → D → K → L alternatif rotasını önermelidir.

**Kural 2: Hedef Bilgisinin Eksik Olması**

IF kullanıcı gitmek istediği hedefi belirtmemişse

THEN sistem kullanıcıya hangi noktaya gitmek istediğini sormalıdır.

## 6. Kuralların Senaryoda Çalışması

Kullanıcı laboratuvara gitmek istediğinde sistem öncelikle bağlantıları kontrol eder.

A–L bağlantısının kapalı olduğunu tespit ettiğinde bu bağlantıyı rota dışı bırakır.

BFS algoritmasını kullanarak alternatif rotaları değerlendirir ve kullanıcıya G → D → K → L rotasını önerir.

Kullanıcı hedef belirtmediğinde ise sistem herhangi bir rota oluşturmak yerine açıklayıcı soru sorar.
