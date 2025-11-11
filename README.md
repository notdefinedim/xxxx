# 📚 ALGORİTMA SORULARI VE CEVAPLARI
## (Çok Detaylı Açıklamalarla - Herkesin Anlayabileceği Şekilde)

---

## 🧩 1. GRUP SORULARI VE CEVAPLARI

### **SORU 1:** Klavyeden girilen ismi ekrana 100 kez yazdıran programın algoritması

**CEVAP:**
```
1. Başla
2. Oku isim
3. sayac = 1
4. Yaz isim
5. sayac = sayac + 1
6. Eğer sayac <= 100 ise 4. adıma git
7. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Bu algoritma, bilgisayara "kullanıcıdan bir isim al ve bu ismi tam 100 kere ekrana yazdır" der.

**Nasıl çalışır adım adım?**
1. **Başla:** Program çalışmaya başlar
2. **Oku isim:** Bilgisayar kullanıcıya "İsminizi girin" der ve bekler. Kullanıcı "Ali" yazarsa, bilgisayar bunu "isim" kutusuna koyar
3. **sayac = 1:** "sayac" adında bir kutu yapar ve içine 1 yazar. Bu kutu kaç kere yazdırdığımızı saymak için
4. **Yaz isim:** Ekrana ismi yazdırır (mesela "Ali")
5. **sayac = sayac + 1:** Sayac kutusundaki sayıyı 1 artırır (1 idi, şimdi 2 oldu)
6. **Eğer sayac <= 100 ise 4. adıma git:** Sayac 100'den küçük veya eşitse, 4. adıma (Yaz isim) geri döner
7. **Bitir:** Sayac 100'ü geçince program biter

**Örnek çalışma:**
- Kullanıcı "Ahmet" giriyor
- 1. sefer: Ahmet yazdırılır, sayac = 2
- 2. sefer: Ahmet yazdırılır, sayac = 3
- ...
- 100. sefer: Ahmet yazdırılır, sayac = 101
- 101 > 100 olduğu için döngü biter

**Neden böyle yapıyoruz?**
Döngü (tekrar) mantığını öğrenmek için. Bilgisayar aynı işi tekrar tekrar yapabilir.

---

### **SORU 2:** 0'dan 300'e kadar olan çift sayıları ekrana yazdıran programın algoritması

**CEVAP:**
```
1. Başla
2. sayac = 0
3. Yaz sayac
4. sayac = sayac + 2
5. Eğer sayac <= 300 ise 3. adıma git
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
0'dan 300'e kadar olan çift sayıları (0, 2, 4, 6, 8, 10... 298, 300) ekrana yazdırır.

**Çift sayı nedir?**
2'ye tam bölünen sayılardır. 0, 2, 4, 6, 8, 10, 12... gibi.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **sayac = 0:** Sayac kutusuna 0 koyar (0 çift sayıdır)
3. **Yaz sayac:** Sayac kutusundaki sayıyı yazdırır (ilk başta 0)
4. **sayac = sayac + 2:** Sayaca 2 ekler (0 idi, şimdi 2 oldu)
5. **Eğer sayac <= 300 ise 3. adıma git:** Sayac 300'den küçük veya eşitse, 3. adıma döner
6. **Bitir:** Sayac 300'ü geçince biter

**Örnek çalışma:**
- 1. tur: 0 yazdırılır, sayac = 2
- 2. tur: 2 yazdırılır, sayac = 4
- 3. tur: 4 yazdırılır, sayac = 6
- ...
- Son tur: 300 yazdırılır, sayac = 302
- 302 > 300 olduğu için biter

**Neden her adımda 2 ekliyoruz?**
Çünkü çift sayılar arasındaki fark hep 2'dir. 0'dan sonra 2, 2'den sonra 4, 4'ten sonra 6...

---

### **SORU 3:** Klavyeden girilen ismi, girilen sayı kadar ekrana yazdıran algoritma

**CEVAP:**
```
1. Başla
2. Oku isim, adet
3. sayac = 1
4. Yaz isim
5. sayac = sayac + 1
6. Eğer sayac <= adet ise 4. adıma git
7. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Kullanıcıdan hem bir isim hem de kaç kere yazdırmak istediğini sorar, sonra o ismi o sayı kadar yazdırır.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku isim, adet:** İki şey sorar:
   - "İsminizi girin" → Kullanıcı "Mehmet" der
   - "Kaç kere yazdırayım?" → Kullanıcı "5" der
3. **sayac = 1:** Sayma kutusuna 1 koyar
4. **Yaz isim:** İsmi yazdırır ("Mehmet")
5. **sayac = sayac + 1:** Sayacı 1 artırır
6. **Eğer sayac <= adet ise 4. adıma git:** Sayac adet sayısından küçük veya eşitse devam eder
7. **Bitir:** İş bitince durur

**Örnek çalışma:**
- Kullanıcı: İsim = "Ayşe", Adet = 3
- 1. tur: Ayşe yazdırılır, sayac = 2
- 2. tur: Ayşe yazdırılır, sayac = 3
- 3. tur: Ayşe yazdırılır, sayac = 4
- 4 > 3 olduğu için biter

**Bu algoritmanın farkı nedir?**
İlk algoritmada hep 100 kere yazdırıyorduk. Bu sefer kullanıcı karar veriyor kaç kere yazdıracağını.

---

### **SORU 4:** 1'den 100'e kadar olan tam sayıların toplamını bulup ekranda gösteren algoritma

**CEVAP:**
```
1. Başla
2. sayi = 1, toplam = 0
3. toplam = toplam + sayi
4. sayi = sayi + 1
5. Eğer sayi <= 100 ise 3. adıma git
6. Yaz toplam
7. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
1+2+3+4+5+...+98+99+100 işlemini yapar. Yani 1'den 100'e kadar olan tüm sayıları toplar.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **sayi = 1, toplam = 0:** İki kutu yapar:
   - "sayi" kutusuna 1 koyar (hangi sayıdayız)
   - "toplam" kutusuna 0 koyar (toplam şimdilik boş)
3. **toplam = toplam + sayi:** Toplam kutusuna, sayı kutusundaki değeri ekler
   - İlk başta: toplam = 0 + 1 = 1
4. **sayi = sayi + 1:** Sayı kutusunu 1 artırır (1 idi, şimdi 2 oldu)
5. **Eğer sayi <= 100 ise 3. adıma git:** Sayı 100'den küçük veya eşitse 3. adıma döner
6. **Yaz toplam:** Toplam kutusundaki sonucu gösterir
7. **Bitir:** İş biter

**Örnek çalışma:**
- 1. tur: toplam = 0 + 1 = 1, sayi = 2
- 2. tur: toplam = 1 + 2 = 3, sayi = 3
- 3. tur: toplam = 3 + 3 = 6, sayi = 4
- 4. tur: toplam = 6 + 4 = 10, sayi = 5
- ...
- 100. tur: toplam = 4950 + 100 = 5050, sayi = 101
- 101 > 100 olduğu için biter ve 5050 yazdırılır

**Sonuç nedir?**
1+2+3+...+100 = 5050

**Neden böyle hesaplıyoruz?**
Bilgisayar büyük hesaplamaları adım adım yapar. İnsan kafadan zor hesaplar, bilgisayar kolayca yapar.

---

### **SORU 5:** 1'den 100'e kadar olan tek sayıların toplamını bulup ekranda gösteren algoritma

**CEVAP:**
```
1. Başla
2. sayi = 1, toplam = 0
3. toplam = toplam + sayi
4. sayi = sayi + 2
5. Eğer sayi <= 100 ise 3. adıma git
6. Yaz toplam
7. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
1+3+5+7+9+...+97+99 işlemini yapar. Sadece tek sayıları toplar.

**Tek sayı nedir?**
2'ye bölündüğünde 1 kalan sayılardır. 1, 3, 5, 7, 9, 11... gibi.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **sayi = 1, toplam = 0:** 
   - "sayi" kutusuna 1 koyar (1 tek sayıdır)
   - "toplam" kutusuna 0 koyar
3. **toplam = toplam + sayi:** Toplama sayıyı ekler
4. **sayi = sayi + 2:** Sayıya 2 ekler (böylece hep tek kalır)
   - 1 + 2 = 3 (tek)
   - 3 + 2 = 5 (tek)
   - 5 + 2 = 7 (tek)
5. **Eğer sayi <= 100 ise 3. adıma git:** 100'e kadar devam eder
6. **Yaz toplam:** Sonucu gösterir
7. **Bitir:** Biter

**Örnek çalışma:**
- 1. tur: toplam = 0 + 1 = 1, sayi = 3
- 2. tur: toplam = 1 + 3 = 4, sayi = 5
- 3. tur: toplam = 4 + 5 = 9, sayi = 7
- 4. tur: toplam = 9 + 7 = 16, sayi = 9
- ...
- Son tur: toplam = ? + 99 = 2500, sayi = 101
- 101 > 100 olduğu için biter

**Sonuç:** 1+3+5+...+99 = 2500

**Neden 2 ekliyoruz?**
Tek sayılar arasındaki fark hep 2'dir. 1'den sonra 3, 3'ten sonra 5...

---

### **SORU 6:** Klavyeden girilen 100 adet sayının toplamını ve ortalamasını bulan algoritma

**CEVAP:**
```
1. Başla
2. toplam = 0, sayac = 1
3. Oku sayi
4. toplam = toplam + sayi
5. sayac = sayac + 1
6. Eğer sayac <= 100 ise 3. adıma git
7. ortalama = toplam / 100
8. Yaz toplam, ortalama
9. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Kullanıcıdan 100 tane sayı ister, hepsini toplar ve ortalamasını hesaplar.

**Ortalama nedir?**
Tüm sayıların toplamını, sayı adedine bölerek bulunur. Mesela 10, 20, 30 sayılarının ortalaması: (10+20+30)÷3 = 60÷3 = 20

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **toplam = 0, sayac = 1:** İki kutu:
   - "toplam" kutusuna 0 (henüz toplam yok)
   - "sayac" kutusuna 1 (kaçıncı sayıdayız)
3. **Oku sayi:** Kullanıcıdan bir sayı ister
   - "1. sayıyı girin" der, kullanıcı mesela 15 girer
4. **toplam = toplam + sayi:** Bu sayıyı toplama ekler
   - toplam = 0 + 15 = 15
5. **sayac = sayac + 1:** Sayacı artırır (şimdi 2. sayıya geçtik)
6. **Eğer sayac <= 100 ise 3. adıma git:** 100 sayı girene kadar devam eder
7. **ortalama = toplam / 100:** Toplamı 100'e böler
8. **Yaz toplam, ortalama:** Her ikisini de gösterir
9. **Bitir:** İş biter

**Örnek çalışma:**
- 1. sayı: 10 → toplam = 10, sayac = 2
- 2. sayı: 20 → toplam = 30, sayac = 3
- 3. sayı: 30 → toplam = 60, sayac = 4
- ...
- 100. sayı: 5 → toplam = 1500, sayac = 101
- ortalama = 1500 ÷ 100 = 15

**Gerçek hayat örneği:**
Sınıfta 100 öğrencinin boyunu ölçüp, ortalama boy hesaplamak gibi.

---

### **SORU 7:** Klavyeden girilen 2 sayı arasındaki sayıları ekrana yazdıran algoritma

**CEVAP:**
```
1. Başla
2. Oku a, b
3. Eğer a < b ise
   3.1 sayac = a
   3.2 Yaz sayac
   3.3 sayac = sayac + 1
   3.4 Eğer sayac <= b ise 3.2'ye git
4. Eğer b < a ise
   4.1 sayac = a
   4.2 Yaz sayac
   4.3 sayac = sayac - 1
   4.4 Eğer sayac >= b ise 4.2'ye git
5. Eğer a == b ise Yaz a
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
İki sayı arasındaki tüm sayıları listeler. Mesela 5 ile 10 arasındaki: 5, 6, 7, 8, 9, 10.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku a, b:** İki sayı ister
   - "İlk sayıyı girin" → mesela 7
   - "İkinci sayıyı girin" → mesela 12
3. **Eğer a < b ise:** İlk sayı küçükse (7 < 12)
   - 3.1: sayac = a (sayac = 7)
   - 3.2: sayacı yazdır (7 yazdırılır)
   - 3.3: sayac = sayac + 1 (sayac = 8)
   - 3.4: sayac <= b ise (8 <= 12) devam et
   - Bu böyle gider: 7, 8, 9, 10, 11, 12
4. **Eğer b < a ise:** İkinci sayı küçükse (mesela a=12, b=7)
   - 4.1: sayac = a (sayac = 12)
   - 4.2: sayacı yazdır (12 yazdırılır)
   - 4.3: sayac = sayac - 1 (sayac = 11)
   - 4.4: sayac >= b ise (11 >= 7) devam et
   - Bu böyle gider: 12, 11, 10, 9, 8, 7
5. **Eğer a == b ise:** İki sayı eşitse, sadece o sayıyı yazdır
6. **Bitir:** İş biter

**Örnekler:**
- a=3, b=7 → Sonuç: 3, 4, 5, 6, 7
- a=10, b=5 → Sonuç: 10, 9, 8, 7, 6, 5
- a=8, b=8 → Sonuç: 8

**Neden iki farklı yol var?**
Çünkü bazen küçükten büyüğe (artarak), bazen büyükten küçüğe (azalarak) saymamız gerekir.

---

### **SORU 8:** 220 öğrencinin vize (%30) ve final (%70) notlarını alarak sınıf ortalamasını bulan algoritma

**CEVAP:**
```
1. Başla
2. sayac = 1, toplam = 0
3. Oku vize, final
4. basari = vize * 0.3 + final * 0.7
5. toplam = toplam + basari
6. sayac = sayac + 1
7. Eğer sayac <= 220 ise 3. adıma git
8. ortalama = toplam / 220
9. Yaz ortalama
10. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
220 öğrencinin ders notunu hesaplar ve sınıf ortalamasını bulur.

**Not hesaplama sistemi nedir?**
- Vize notu %30 etkili
- Final notu %70 etkili
- Başarı notu = (Vize × 0.3) + (Final × 0.7)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **sayac = 1, toplam = 0:**
   - "sayac" = kaçıncı öğrenci (1'den başlar)
   - "toplam" = tüm başarı notlarının toplamı (0'dan başlar)
3. **Oku vize, final:** Her öğrenci için 2 not ister
   - "1. öğrencinin vize notu:" → mesela 60
   - "1. öğrencinin final notu:" → mesela 80
4. **basari = vize * 0.3 + final * 0.7:** Başarı notunu hesaplar
   - basari = 60 × 0.3 + 80 × 0.7 = 18 + 56 = 74
5. **toplam = toplam + basari:** Bu notu toplama ekler
   - toplam = 0 + 74 = 74
6. **sayac = sayac + 1:** Sonraki öğrenciye geçer (sayac = 2)
7. **Eğer sayac <= 220 ise 3. adıma git:** 220 öğrenci bitene kadar devam
8. **ortalama = toplam / 220:** Tüm notların ortalaması
9. **Yaz ortalama:** Sınıf ortalamasını gösterir
10. **Bitir:** İş biter

**Örnek hesaplama:**
- 1. öğrenci: vize=60, final=80 → başarı=74
- 2. öğrenci: vize=50, final=70 → başarı=64
- 3. öğrenci: vize=70, final=90 → başarı=78
- ...
- 220. öğrenci: vize=65, final=75 → başarı=72
- Toplam = 15400 (varsayalım)
- Ortalama = 15400 ÷ 220 = 70

**Gerçek hayat örneği:**
Üniversitede dersin geçme notu bu şekilde hesaplanır.

---

### **SORU 9:** 300 işçinin çocuk sayısına göre alacağı aile yardımını hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. sayac = 300, toplam = 0
3. Oku maas, cocukSayisi
4. Eğer cocukSayisi == 1 ise toplam = toplam + maas * 0.05, 7. adıma git
5. Eğer cocukSayisi == 2 ise toplam = toplam + maas * 0.1, 7. adıma git
6. Eğer cocukSayisi >= 3 ise toplam = toplam + maas * 0.15, değilse toplam = toplam + 0
7. sayac = sayac - 1
8. Eğer sayac >= 1 ise 3. adıma git
9. Yaz toplam
10. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
300 işçinin her birine, çocuk sayısına göre aile yardımı verir ve toplam yardım miktarını hesaplar.

**Yardım sistemi nasıl?**
- 0 çocuk: Yardım yok (%0)
- 1 çocuk: Maaşın %5'i
- 2 çocuk: Maaşın %10'u
- 3+ çocuk: Maaşın %15'i

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **sayac = 300, toplam = 0:**
   - "sayac" = kaç işçi kaldı (300'den geriye sayar)
   - "toplam" = toplam yardım miktarı
3. **Oku maas, cocukSayisi:** Her işçi için sorar:
   - "Maaşınız ne kadar?" → mesela 5000 lira
   - "Kaç çocuğunuz var?" → mesela 2
4. **Eğer cocukSayisi == 1 ise:** 1 çocuk varsa
   - Yardım = maaş × 0.05 = 5000 × 0.05 = 250 lira
   - Bu yardımı toplama ekler, 7. adıma atlar
5. **Eğer cocukSayisi == 2 ise:** 2 çocuk varsa
   - Yardım = maaş × 0.1 = 5000 × 0.1 = 500 lira
   - Bu yardımı toplama ekler, 7. adıma atlar
6. **Eğer cocukSayisi >= 3 ise:** 3 veya daha fazla çocuk varsa
   - Yardım = maaş × 0.15 = 5000 × 0.15 = 750 lira
   - Yoksa (0 çocuk) yardım = 0
7. **sayac = sayac - 1:** Bir işçiyi daha işledi (299 kaldı)
8. **Eğer sayac >= 1 ise 3. adıma git:** Daha işçi varsa devam et
9. **Yaz toplam:** Toplam yardım miktarını göster
10. **Bitir:** İş biter

**Örnek hesaplama:**
- 1. işçi: maaş=4000, çocuk=1 → yardım=200, toplam=200
- 2. işçi: maaş=6000, çocuk=3 → yardım=900, toplam=1100
- 3. işçi: maaş=5000, çocuk=0 → yardım=0, toplam=1100
- ...
- 300. işçi: maaş=7000, çocuk=2 → yardım=700, toplam=425000 (varsayım)

**Gerçek hayat örneği:**
Şirketlerin işçilerine verdiği aile yardımı sistemi böyle çalışır.

---

## 🧩 2. GRUP SORULARI VE CEVAPLARI

### **SORU 1:** Klavyeden girilen 2 sayının aritmetik ortalamasını bulan algoritma

**CEVAP:**
```
1. Başla
2. Oku a, b
3. sonuc = (a + b) / 2
4. Yaz sonuc
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
İki sayının aritmetik ortalamasını (yani ikisinin ortasındaki değeri) hesaplar.

**Aritmetik ortalama nedir?**
Sayıları toplayıp, sayı adedine bölerek bulunur. İki sayı için: (sayı1 + sayı2) ÷ 2

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku a, b:** İki sayı ister
   - "İlk sayıyı girin:" → mesela 10
   - "İkinci sayıyı girin:" → mesela 20
3. **sonuc = (a + b) / 2:** Ortalamayı hesaplar
   - sonuc = (10 + 20) ÷ 2 = 30 ÷ 2 = 15
4. **Yaz sonuc:** Sonucu gösterir (15)
5. **Bitir:** İş biter

**Başka örnekler:**
- 5 ve 9 → (5+9)÷2 = 14÷2 = 7
- 100 ve 200 → (100+200)÷2 = 300÷2 = 150
- 3 ve 7 → (3+7)÷2 = 10÷2 = 5

**Gerçek hayat örneği:**
İki sınav notunuzun ortalamasını hesaplamak. Matematik: 80, Fizik: 90 → Ortalama: 85

**Neden ortalama önemli?**
Ortalama, sayıların genel durumunu gösterir. Çok küçük veya çok büyük sayılar varsa, bunların etkisini dengeler.

---

### **SORU 2:** Kullanıcıdan bir kenarı alınan karenin çevresini ve alanını bulan algoritma

**CEVAP:**
```
1. Başla
2. Oku k (karenin bir kenarı)
3. cevre = 4 * k
4. alan = k * k
5. Yaz cevre, alan
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Karenin bir kenarının uzunluğunu alarak, çevresini ve alanını hesaplar.

**Kare nedir?**
Dört kenarı eşit, dört açısı 90 derece olan geometrik şekil.

**Kare formülleri:**
- Çevre = 4 × kenar (dört kenarın toplamı)
- Alan = kenar × kenar (kenar karesi)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku k:** Bir kenar uzunluğu ister
   - "Karenin kenar uzunluğunu girin:" → mesela 5 cm
3. **cevre = 4 * k:** Çevreyi hesaplar
   - cevre = 4 × 5 = 20 cm
4. **alan = k * k:** Alanı hesaplar
   - alan = 5 × 5 = 25 cm²
5. **Yaz cevre, alan:** Her ikisini de gösterir
   - "Çevre: 20 cm, Alan: 25 cm²"
6. **Bitir:** İş biter

**Başka örnekler:**
- Kenar = 3 cm → Çevre = 12 cm, Alan = 9 cm²
- Kenar = 10 m → Çevre = 40 m, Alan = 100 m²
- Kenar = 2.5 mm → Çevre = 10 mm, Alan = 6.25 mm²

**Gerçek hayat örneği:**
Kare şeklindeki bir bahçenin etrafına çit çekeceksiniz. Çevreyi bilmek çit uzunluğunu, alanı bilmek çim miktarını verir.

**Neden bu hesaplar önemli?**
- Çevre: Kenarların toplamı (çit, çerçeve hesabı için)
- Alan: İç kısımın büyüklüğü (boya, halı hesabı için)

---

### **SORU 3:** Klavyeden girilen sayının tek ya da çift olduğunu gösteren algoritma

**CEVAP:**
```
1. Başla
2. Oku sayi
3. Eğer sayi % 2 == 0 ise Yaz 'Sayı çifttir'
4. Değilse Yaz 'Sayı tektir'
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Girilen sayının tek mi çift mi olduğunu belirler.

**Tek ve çift sayılar nedir?**
- Çift sayılar: 2'ye tam bölünen sayılar (0, 2, 4, 6, 8, 10...)
- Tek sayılar: 2'ye tam bölünmeyen sayılar (1, 3, 5, 7, 9, 11...)

**Mod (%) işlemi nedir?**
Bölme işleminden kalanı verir.
- 8 % 2 = 0 (8÷2=4, kalan 0)
- 9 % 2 = 1 (9÷2=4, kalan 1)
- 10 % 2 = 0 (10÷2=5, kalan 0)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku sayi:** Bir sayı ister
   - "Bir sayı girin:" → mesela 15
3. **Eğer sayi % 2 == 0 ise:** Sayının 2'ye bölümünden kalan 0 mı?
   - 15 % 2 = 1 (çünkü 15÷2=7, kalan 1)
   - 1 ≠ 0 olduğu için çift değil
4. **Değilse:** Kalan 0 değilse
   - "Sayı tektir" yazar
5. **Bitir:** İş biter

**Başka örnekler:**
- 12 → 12%2=0 → Çift
- 7 → 7%2=1 → Tek
- 0 → 0%2=0 → Çift
- 101 → 101%2=1 → Tek

**Gerçek hayat örneği:**
- Çift numaralı evler yolun bir tarafında, tek numaralı evler diğer tarafında
- Çift günlerde A plakalı arabalar, tek günlerde B plakalı arabalar gidebilir

**Bu neden önemli?**
Programlamada sayıları gruplara ayırmak için kullanılır. Mesela çift sıradaki öğrenciler A sınıfına, tek sıradakiler B sınıfına.

---

### **SORU 4:** Klavyeden yol ve aracın hız bilgisi alınarak ne kadar sürede yolun tamamlanacağını hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. Oku yol, hiz
3. sure = yol / hiz
4. Yaz sure
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Belirli bir yolu, belirli bir hızla gittiğinizde ne kadar sürede tamamlayacağınızı hesaplar.

**Formül nedir?**
Süre = Yol ÷ Hız
- Yol: km cinsinden mesafe
- Hız: km/saat cinsinden hız
- Süre: saat cinsinden zaman

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku yol, hiz:** İki bilgi ister
   - "Gidilecek yol kaç km?" → mesela 240 km
   - "Aracın hızı kaç km/saat?" → mesela 80 km/saat
3. **sure = yol / hiz:** Süreyi hesaplar
   - sure = 240 ÷ 80 = 3 saat
4. **Yaz sure:** Sonucu gösterir
   - "Yol 3 saatte tamamlanır"
5. **Bitir:** İş biter

**Başka örnekler:**
- Yol=100 km, Hız=50 km/saat → Süre=2 saat
- Yol=300 km, Hız=60 km/saat → Süre=5 saat
- Yol=150 km, Hız=100 km/saat → Süre=1.5 saat

**Gerçek hayat örnekleri:**
- İstanbul'dan Ankara'ya gitmek (450 km, 90 km/saat → 5 saat)
- Evden işe gitmek (30 km, 60 km/saat → 0.5 saat = 30 dakika)
- Tatil yerine gitmek (600 km, 80 km/saat → 7.5 saat)

**Bu hesap neden önemli?**
- Yolculuk planı yapmak için
- Yakıt hesabı yapmak için
- Randevuya zamanında varmak için

**Dikkat edilecekler:**
- Hız sabit kabul edilir (gerçekte trafik, mola vs. vardır)
- Yol ve hız aynı birimde olmalı (km ve km/saat gibi)

---

### **SORU 5:** Klavyeden girilen üç adet sayıdan en büyük olanı bulan algoritma

**CEVAP:**
```
1. Başla
2. Oku a, b, c
3. Eğer a > b ve a > c ise Yaz 'a en büyüktür'
4. Değilse Eğer b > a ve b > c ise Yaz 'b en büyüktür'
5. Aksi halde Yaz 'c en büyüktür'
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Üç sayı arasından en büyüğünü bulur ve hangi sayının en büyük olduğunu söyler.

**Karşılaştırma mantığı:**
Üç sayıyı ikişer ikişer karşılaştırır. Bir sayı diğer ikisinden de büyükse, o en büyüktür.

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku a, b, c:** Üç sayı ister
   - "İlk sayı:" → mesela 15
   - "İkinci sayı:" → mesela 8
   - "Üçüncü sayı:" → mesela 23
3. **Eğer a > b ve a > c ise:** İlk sayı diğer ikisinden büyük mü?
   - 15 > 8? Evet. 15 > 23? Hayır.
   - İki şart da sağlanmadığı için bu blok çalışmaz
4. **Değilse Eğer b > a ve b > c ise:** İkinci sayı diğer ikisinden büyük mü?
   - 8 > 15? Hayır.
   - İlk şart bile sağlanmadığı için bu blok da çalışmaz
5. **Aksi halde:** Yukarıdaki şartlar sağlanmazsa
   - "c en büyüktür" yazar (23 gerçekten en büyük)
6. **Bitir:** İş biter

**Başka örnekler:**
- a=50, b=30, c=20 → "a en büyüktür" (50)
- a=10, b=40, c=25 → "b en büyüktür" (40)
- a=5, b=12, c=35 → "c en büyüktür" (35)

**Özel durumlar:**
- a=10, b=10, c=5 → İlk şart: 10>10? Hayır. İkinci şart: 10>10? Hayır. → "c en büyüktür" der (yanlış!)
  
**Algoritmanın eksikliği:**
Eşit sayılar olduğunda yanlış sonuç verebilir. Daha gelişmiş versiyonlarda >= (büyük eşit) kullanılır.

**Gerçek hayat örnekleri:**
- Üç mağazadaki fiyatları karşılaştırıp en pahalısını bulmak
- Üç öğrencinin notunu karşılaştırıp en yüksek notu bulmak
- Üç şehirin nüfusunu karşılaştırıp en kalabalığını bulmak

---

### **SORU 6:** Klavyeden girilen fiyatı KDV (%18) ekleyerek ekrana yazdıran algoritma

**CEVAP:**
```
1. Başla
2. Oku fiyat
3. fiyat = fiyat + fiyat * 18 / 100
4. Yaz fiyat
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Bir ürünün KDV'siz fiyatını alır, %18 KDV ekleyerek KDV'li fiyatı hesaplar.

**KDV nedir?**
Katma Değer Vergisi. Türkiye'de çoğu ürüne %18 vergi eklenir. Bu vergiyi müşteri öder, devlete gider.

**KDV hesaplama formülü:**
KDV'li Fiyat = KDV'siz Fiyat + (KDV'siz Fiyat × 18 ÷ 100)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku fiyat:** KDV'siz fiyatı ister
   - "Ürünün KDV'siz fiyatı:" → mesela 100 lira
3. **fiyat = fiyat + fiyat * 18 / 100:** KDV'yi hesaplar ve ekler
   - KDV miktarı = 100 × 18 ÷ 100 = 18 lira
   - KDV'li fiyat = 100 + 18 = 118 lira
   - fiyat değişkeni artık 118 lira
4. **Yaz fiyat:** KDV'li fiyatı gösterir
   - "KDV'li fiyat: 118 lira"
5. **Bitir:** İş biter

**Hesaplama adımları:**
- Adım 1: fiyat * 18 = 100 * 18 = 1800
- Adım 2: 1800 / 100 = 18 (KDV miktarı)
- Adım 3: fiyat + 18 = 100 + 18 = 118 (toplam fiyat)

**Başka örnekler:**
- 50 lira → KDV: 9 lira → Toplam: 59 lira
- 200 lira → KDV: 36 lira → Toplam: 236 lira
- 1000 lira → KDV: 180 lira → Toplam: 1180 lira

**Gerçek hayat örnekleri:**
- Mağazadaki etiket fiyatı 84.75 lira ise, KDV'siz fiyat yaklaşık 72 lira
- Restoranda hesap: Yemek 85 lira + KDV 15.3 lira = 100.3 lira
- Elektrik faturası: Elektrik 150 lira + KDV 27 lira = 177 lira

**Neden KDV var?**
Devletin gelir kaynağı. Bu parayla yol, hastane, okul yapılır.

---

## 🧩 3. GRUP SORULARI VE CEVAPLARI

### **SORU 1:** Kullanıcının girdiği iki sayının karelerinin toplamını görüntüleyen algoritma

**CEVAP:**
```
1. Başla
2. Oku A, B
3. sonuc = (A * A) + (B * B)
4. Yaz sonuc
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
İki sayının her birinin karesini alır, sonra bu kareleri toplar. Yani A² + B² işlemini yapar.

**Kare nedir?**
Bir sayının kendisiyle çarpılması. 5² = 5 × 5 = 25

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku A, B:** İki sayı ister
   - "İlk sayıyı girin:" → mesela 3
   - "İkinci sayıyı girin:" → mesela 4
3. **sonuc = (A * A) + (B * B):** Karelerin toplamını hesaplar
   - A² = 3 × 3 = 9
   - B² = 4 × 4 = 16
   - sonuc = 9 + 16 = 25
4. **Yaz sonuc:** Sonucu gösterir (25)
5. **Bitir:** İş biter

**Başka örnekler:**
- A=2, B=5 → 2²+5² = 4+25 = 29
- A=1, B=1 → 1²+1² = 1+1 = 2
- A=10, B=0 → 10²+0² = 100+0 = 100
- A=6, B=8 → 6²+8² = 36+64 = 100

**Matematikteki önemi:**
Bu formül Pisagor teoremiyle ilgili. Dik üçgende hipotenüsün karesi = iki kenarın karelerinin toplamı.

**Gerçek hayat örnekleri:**
- Televizyon boyutu: En=60cm, Boy=80cm → Köşegen=√(60²+80²)=100cm
- İki kuvvetin bileşkesi: F1=3N, F2=4N → Toplam kuvvet=√(3²+4²)=5N
- Koordinat sisteminde iki nokta arası mesafe

**Neden karelerin toplamı önemli?**
- Geometri problemlerinde
- Fizik hesaplarında (kuvvet, hız bileşenleri)
- İstatistikte (varyans hesabı)

---

### **SORU 2:** Klavyeden girilen tamsayının sıfır, pozitif ya da negatif olduğunu ekrana yazan algoritma

**CEVAP:**
```
1. Başla
2. Oku sayi
3. Eğer sayi < 0 ise Yaz 'Negatif'
4. Eğer sayi > 0 ise Yaz 'Pozitif'
5. Değilse Yaz 'Sıfır'
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Girilen sayının hangi kategoride olduğunu belirler: pozitif, negatif veya sıfır.

**Sayı türleri nedir?**
- Negatif sayılar: 0'dan küçük (..., -3, -2, -1)
- Sıfır: Ne pozitif ne negatif (0)
- Pozitif sayılar: 0'dan büyük (1, 2, 3, ...)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku sayi:** Bir sayı ister
   - "Bir sayı girin:" → mesela -5
3. **Eğer sayi < 0 ise:** Sayı sıfırdan küçük mü?
   - -5 < 0? Evet!
   - "Negatif" yazar ve 6. adıma atlar
4. **Eğer sayi > 0 ise:** Bu adım atlanır (çünkü 3. şart sağlandı)
5. **Değilse:** Bu adım da atlanır
6. **Bitir:** İş biter

**Başka örnekler:**
- sayi = 15:
  - 15 < 0? Hayır
  - 15 > 0? Evet → "Pozitif"
- sayi = 0:
  - 0 < 0? Hayır
  - 0 > 0? Hayır
  - Değilse → "Sıfır"
- sayi = -100:
  - -100 < 0? Evet → "Negatif"

**Gerçek hayat örnekleri:**
- Banka hesabı: +500 lira (pozitif), -200 lira (negatif), 0 lira (sıfır)
- Sıcaklık: +25°C (pozitif), -10°C (negatif), 0°C (sıfır/donma noktası)
- Rakım: Deniz seviyesi üstü (+), deniz seviyesi altı (-), deniz seviyesi (0)

**Bu ayrım neden önemli?**
- Matematiksel işlemlerde farklı kurallar var
- Grafiklerde farklı bölgelerde gösterilir
- Programlarda farklı işlemler yapılabilir

---

### **SORU 3:** Klavyeden girilen bir ürünün alış fiyatı ve kâr oranına göre satış fiyatını hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. Oku alis, kar
3. satis = alis + (alis * kar / 100)
4. Yaz satis
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Bir ürünü ne kadara aldığınızı ve ne kadar kâr etmek istediğinizi sorar, satış fiyatını hesaplar.

**Kâr hesabı nasıl yapılır?**
Satış Fiyatı = Alış Fiyatı + Kâr
Kâr = Alış Fiyatı × (Kâr Oranı ÷ 100)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku alis, kar:** İki bilgi ister
   - "Ürünü kaça aldınız?" → mesela 80 lira
   - "Kâr oranı kaç %?" → mesela 25 (yani %25)
3. **satis = alis + (alis * kar / 100):** Satış fiyatını hesaplar
   - Kâr miktarı = 80 × 25 ÷ 100 = 20 lira
   - Satış fiyatı = 80 + 20 = 100 lira
4. **Yaz satis:** Sonucu gösterir (100 lira)
5. **Bitir:** İş biter

**Hesaplama adımları:**
- Adım 1: alis * kar = 80 * 25 = 2000
- Adım 2: 2000 / 100 = 20 (kâr miktarı)
- Adım 3: alis + 20 = 80 + 20 = 100 (satış fiyatı)

**Başka örnekler:**
- Alış=50 lira, Kâr=%40 → Satış=70 lira (20 lira kâr)
- Alış=200 lira, Kâr=%15 → Satış=230 lira (30 lira kâr)
- Alış=1000 lira, Kâr=%5 → Satış=1050 lira (50 lira kâr)

**Gerçek hayat örnekleri:**
- Mağaza sahibi: Gömleği 60 liraya alır, %30 kârla 78 liraya satar
- Kitap satıcısı: Kitabı 15 liraya alır, %50 kârla 22.5 liraya satar
- Telefon bayii: Telefonu 2000 liraya alır, %20 kârla 2400 liraya satar

**Kâr oranları neden farklı?**
- Lüks ürünlerde kâr oranı yüksek (%100-200)
- Temel ihtiyaçlarda kâr oranı düşük (%5-15)
- Rekabet fazla olan yerlerde kâr oranı düşük

**Bu hesap neden önemli?**
- İşletmelerin gelir planlaması için
- Fiyat belirleme stratejisi için
- Kârlılık analizi için

---

### **SORU 4:** Klavyeden girilen sayının 3'e ve 5'e tam bölünüp bölünmediğini belirleyen algoritma

**CEVAP:**
```
1. Başla
2. Oku sayi
3. Eğer (sayi % 3 == 0) ve (sayi % 5 == 0) ise Yaz 'Tam bölünüyor'
4. Değilse Yaz 'Tam bölünmüyor'
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Girilen sayının hem 3'e hem 5'e tam bölünüp bölünmediğini kontrol eder.

**Tam bölünme nedir?**
Bir sayı diğerine bölündüğünde kalan 0 ise, tam bölünür. Mod (%) işlemi kalanı verir.

**"VE" mantığı:**
İki şartın da aynı anda sağlanması gerekir:
- Sayı % 3 == 0 (3'e tam bölünmeli)
- VE
- Sayı % 5 == 0 (5'e tam bölünmeli)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku sayi:** Bir sayı ister
   - "Bir sayı girin:" → mesela 30
3. **Eğer (sayi % 3 == 0) ve (sayi % 5 == 0) ise:** İki kontrolü yapar
   - 30 % 3 = 0 (30÷3=10, kalan 0) ✓
   - 30 % 5 = 0 (30÷5=6, kalan 0) ✓
   - Her iki şart da sağlandığı için "Tam bölünüyor" yazar
4. **Değilse:** Bu adım atlanır
5. **Bitir:** İş biter

**Başka örnekler:**
- sayi = 15:
  - 15 % 3 = 0 ✓
  - 15 % 5 = 0 ✓
  - Her ikisi de 0 → "Tam bölünüyor"
- sayi = 12:
  - 12 % 3 = 0 ✓
  - 12 % 5 = 2 ✗
  - Biri sağlanmadı → "Tam bölünmüyor"
- sayi = 25:
  - 25 % 3 = 1 ✗
  - 25 % 5 = 0 ✓
  - Biri sağlanmadı → "Tam bölünmüyor"

**Hangi sayılar hem 3'e hem 5'e bölünür?**
15'in katları: 15, 30, 45, 60, 75, 90, 105, 120...

**Neden 15'in katları?**
Çünkü 3 ve 5'in en küçük ortak katı 15'tir. (3×5=15)

**Gerçek hayat örnekleri:**
- 15 dakikada bir otobüs var, 15'in katları dakikalarda otobüs gelir
- Bir üründen 3'lü ve 5'li paketler yapılıyorsa, 15'in katları olan miktarlarda hem 3'lü hem 5'li paket yapılabilir
- Müzik ritmi: 3/4 ve 5/4 lük ritimlerin ortak noktaları

**Bu kontrolün programlamadaki önemi:**
- Şartlı durumlar test etmek için
- Matematiksel kuralları kontrol etmek için
- Mantıksal işlemleri öğrenmek için

---

### **SORU 5:** Vize (%30) ve final (%70) notlarına göre öğrencinin geçip geçmediğini gösteren algoritma

**CEVAP:**
```
1. Başla
2. Oku vize, final
3. sonuc = vize * 0.3 + final * 0.7
4. Eğer sonuc >= 55 ve final >= 60 ise Yaz 'Geçti'
5. Değilse Yaz 'Kaldı'
6. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Üniversitedeki geçme sistemini simüle eder. Öğrencinin vize ve final notuna göre dersi geçip geçemeyeceğini söyler.

**Geçme kriterleri nedir?**
İki şart da sağlanmalı:
1. Genel ortalama en az 55 olmalı
2. Final notu en az 60 olmalı

**Not hesaplama sistemi:**
- Vize notu %30 etkili (0.3 ile çarpılır)
- Final notu %70 etkili (0.7 ile çarpılır)
- Toplam = (Vize × 0.3) + (Final × 0.7)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku vize, final:** İki not ister
   - "Vize notunuz:" → mesela 70
   - "Final notunuz:" → mesela 65
3. **sonuc = vize * 0.3 + final * 0.7:** Genel ortamayı hesaplar
   - sonuc = 70 × 0.3 + 65 × 0.7 = 21 + 45.5 = 66.5
4. **Eğer sonuc >= 55 ve final >= 60 ise:** İki şartı kontrol eder
   - 66.5 >= 55? Evet ✓
   - 65 >= 60? Evet ✓
   - Her iki şart da sağlandı → "Geçti" yazar
5. **Değilse:** Bu adım atlanır
6. **Bitir:** İş biter

**Başka örnekler:**

**Örnek 1:** Vize=60, Final=80
- Ortalama = 60×0.3 + 80×0.7 = 18+56 = 74
- 74 >= 55? Evet ✓
- 80 >= 60? Evet ✓
- Sonuç: "Geçti"

**Örnek 2:** Vize=90, Final=50
- Ortalama = 90×0.3 + 50×0.7 = 27+35 = 62
- 62 >= 55? Evet ✓
- 50 >= 60? Hayır ✗
- Sonuç: "Kaldı" (Final şartı sağlanmadı)

**Örnek 3:** Vize=40, Final=70
- Ortalama = 40×0.3 + 70×0.7 = 12+49 = 61
- 61 >= 55? Evet ✓
- 70 >= 60? Evet ✓
- Sonuç: "Geçti"

**Örnek 4:** Vize=30, Final=65
- Ortalama = 30×0.3 + 65×0.7 = 9+45.5 = 54.5
- 54.5 >= 55? Hayır ✗
- 65 >= 60? Evet ✓
- Sonuç: "Kaldı" (Ortalama şartı sağlanmadı)

**Neden iki şart var?**
1. **Ortalama şartı (55):** Genel başarıyı ölçer
2. **Final şartı (60):** Final sınavının önemini vurgular

**Gerçek hayat durumları:**
- Öğrenci final sınavına odaklanmalı (ağırlığı %70)
- Vize de önemli, ihmal edilmemeli (%30)
- Final 60'tan düşükse, vize ne kadar yüksek olursa olsun kalmış olur

**Bu sistemin mantığı:**
- Final sınavı, öğrencinin gerçek bilgisini ölçer
- Vize, dönem boyunca çalışmayı teşvik eder
- İki şart da sağlanarak, hem sürekli çalışma hem de sınav başarısı aranır

---

### **SORU 6:** Maaş ve çocuk sayısına göre aile yardımını hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. Oku maas, cocukSayisi
3. Eğer cocukSayisi == 1 ise yardim = maas * 0.05
4. Eğer cocukSayisi == 2 ise yardim = maas * 0.10
5. Eğer cocukSayisi >= 3 ise yardim = maas * 0.15
6. Eğer cocukSayisi == 0 ise Yaz 'Ek yardım yoktur'
7. Yaz yardim
8. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Bir işçinin maaşına ve çocuk sayısına göre alacağı aile yardım miktarını hesaplar.

**Yardım sistemi nasıl çalışır?**
- 0 çocuk: Yardım yok (%0)
- 1 çocuk: Maaşın %5'i
- 2 çocuk: Maaşın %10'u
- 3 veya daha fazla çocuk: Maaşın %15'i

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku maas, cocukSayisi:** İki bilgi ister
   - "Maaşınız ne kadar?" → mesela 6000 lira
   - "Kaç çocuğunuz var?" → mesela 2
3. **Eğer cocukSayisi == 1 ise:** 1 çocuk mu? Hayır, 2 çocuk var
4. **Eğer cocukSayisi == 2 ise:** 2 çocuk mu? Evet!
   - yardim = 6000 × 0.10 = 600 lira
   - 7. adıma atlar
5. **Eğer cocukSayisi >= 3 ise:** Bu kontrol atlanır
6. **Eğer cocukSayisi == 0 ise:** Bu kontrol atlanır
7. **Yaz yardim:** Yardım miktarını gösterir (600 lira)
8. **Bitir:** İş biter

**Başka örnekler:**

**Örnek 1:** Maaş=4000 lira, Çocuk=1
- yardim = 4000 × 0.05 = 200 lira

**Örnek 2:** Maaş=8000 lira, Çocuk=4
- yardim = 8000 × 0.15 = 1200 lira (3+ çocuk kuralı)

**Örnek 3:** Maaş=5000 lira, Çocuk=0
- "Ek yardım yoktur" mesajı

**Örnek 4:** Maaş=10000 lira, Çocuk=3
- yardim = 10000 × 0.15 = 1500 lira

**Yardım miktarları tablosu:**
| Maaş    | 1 Çocuk | 2 Çocuk | 3+ Çocuk |
|---------|---------|---------|----------|
| 3000 TL | 150 TL  | 300 TL  | 450 TL   |
| 5000 TL | 250 TL  | 500 TL  | 750 TL   |
| 8000 TL | 400 TL  | 800 TL  | 1200 TL  |
| 10000 TL| 500 TL  | 1000 TL | 1500 TL  |

**Gerçek hayat uygulamaları:**
- Kamu kurumlarında aile yardımı sistemi
- Özel şirketlerde çocuk yardımı
- Sosyal güvenlik sistemleri
- Vergi indirimleri

**Bu sistemin amaçları:**
- Çocuklu aileleri desteklemek
- Doğum oranını teşvik etmek
- Sosyal adaleti sağlamak
- Aile refahını artırmak

**Algoritmanın eksikliği:**
Algoritma çocuk sayısı 0 olduğunda sadece mesaj veriyor, yardim değişkenini 0 yapmıyor. Daha iyi olurdu:
```
6. Eğer cocukSayisi == 0 ise yardim = 0
```

---

### **SORU 7:** İşçinin çalıştığı saat ve saat ücretine göre alacağı ücreti hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. Oku saat, ucret
3. Eğer saat < 40 ise
   maas = saat * ucret
   Yaz maas
   Git 6. adıma
4. Eğer saat >= 40 ise
   prim = (saat - 40) * ucret * 2
   maas = 40 * ucret + prim
   Yaz maas
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
İşçinin çalışma saatine göre maaşını hesaplar. 40 saatten fazla çalışırsa fazla mesai primi alır.

**Mesai sistemi nasıl?**
- İlk 40 saat: Normal ücret
- 40 saat üzeri: 2 katı ücret (mesai primi)

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku saat, ucret:** İki bilgi ister
   - "Kaç saat çalıştınız?" → mesela 45 saat
   - "Saatlik ücret ne kadar?" → mesela 20 lira
3. **Eğer saat < 40 ise:** 45 < 40? Hayır
4. **Eğer saat >= 40 ise:** 45 >= 40? Evet!
   - prim = (45 - 40) × 20 × 2 = 5 × 20 × 2 = 200 lira
   - maas = 40 × 20 + 200 = 800 + 200 = 1000 lira
   - 1000 lira yazdırılır
5. **Bitir:** İş biter

**Başka örnekler:**

**Örnek 1:** Saat=35, Ücret=15 lira/saat
- 35 < 40 olduğu için normal hesap
- maas = 35 × 15 = 525 lira

**Örnek 2:** Saat=50, Ücret=25 lira/saat
- 50 >= 40 olduğu için mesai primi var
- Normal kısım: 40 × 25 = 1000 lira
- Mesai kısmı: 10 × 25 × 2 = 500 lira  
- Toplam: 1000 + 500 = 1500 lira

**Örnek 3:** Saat=40, Ücret=30 lira/saat
- 40 >= 40 olduğu için 4. şart çalışır
- prim = (40 - 40) × 30 × 2 = 0 lira
- maas = 40 × 30 + 0 = 1200 lira

**Hesaplama tablosu:**
| Saat | Ücret/Saat | Normal | Mesai | Toplam |
|------|------------|--------|-------|--------|
| 30   | 20 TL      | 600 TL | 0 TL  | 600 TL |
| 40   | 20 TL      | 800 TL | 0 TL  | 800 TL |
| 45   | 20 TL      | 800 TL | 200 TL| 1000 TL|
| 50   | 20 TL      | 800 TL | 400 TL| 1200 TL|

**Gerçek hayat uygulamaları:**
- Fabrika işçilerinin maaş hesabı
- İnşaat işçilerinin günlük ücreti
- Güvenlik görevlilerinin mesai primi
- Kargo şirketi çalışanlarının saatlik ücreti

**Bu sistemin faydaları:**
- Fazla çalışanı teşvik eder
- İşveren için esnek işgücü sağlar
- İşçi için ek gelir imkanı
- Yasal mesai düzenlemelerine uygun

**Neden 2 katı ücret?**
- Yasal zorunluluk (İş Kanunu)
- Fazla çalışma teşviki
- İşçi sağlığını koruma (fazla çalışmayı caydırma)
- Sosyal adalet

---

### **SORU 8:** Klavyeden iki kenarı ve aradaki açısı verilen üçgenin alanını bulan algoritma

**CEVAP:**
```
1. Başla
2. Oku a, b, aci
3. alan = a * b * sin(aci) / 2
4. Yaz alan
5. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Üçgenin iki kenarı ve bu kenarlar arasındaki açı bilindiğinde, üçgenin alanını hesaplar.

**Üçgen alan formülü:**
Alan = (kenar1 × kenar2 × sinüs(açı)) ÷ 2

**Sinüs nedir?**
Trigonometrik bir fonksiyon. Açının değerine göre 0 ile 1 arasında değer alır.
- sin(30°) = 0.5
- sin(60°) = 0.866
- sin(90°) = 1

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku a, b, aci:** Üç bilgi ister
   - "İlk kenar uzunluğu:" → mesela 6 cm
   - "İkinci kenar uzunluğu:" → mesela 8 cm
   - "Aralarındaki açı:" → mesela 90 derece
3. **alan = a * b * sin(aci) / 2:** Alanı hesaplar
   - alan = 6 × 8 × sin(90°) ÷ 2
   - alan = 6 × 8 × 1 ÷ 2 = 48 ÷ 2 = 24 cm²
4. **Yaz alan:** Sonucu gösterir (24 cm²)
5. **Bitir:** İş biter

**Başka örnekler:**

**Örnek 1:** a=10 cm, b=12 cm, açı=30°
- alan = 10 × 12 × sin(30°) ÷ 2
- alan = 10 × 12 × 0.5 ÷ 2 = 120 × 0.5 ÷ 2 = 30 cm²

**Örnek 2:** a=5 m, b=7 m, açı=60°
- alan = 5 × 7 × sin(60°) ÷ 2  
- alan = 5 × 7 × 0.866 ÷ 2 = 35 × 0.866 ÷ 2 ≈ 15.16 m²

**Örnek 3:** a=4 mm, b=9 mm, açı=45°
- alan = 4 × 9 × sin(45°) ÷ 2
- alan = 4 × 9 × 0.707 ÷ 2 = 36 × 0.707 ÷ 2 ≈ 12.73 mm²

**Özel durumlar:**
- Açı 90° ise: Dik üçgen, sin(90°)=1, alan=(a×b)÷2
- Açı 60° ise: Eşkenar üçgen parçası, sin(60°)≈0.866
- Açı 30° ise: sin(30°)=0.5, alan yarıya iner

**Gerçek hayat örnekleri:**
- Arsa ölçümü: İki sınır ve aralarındaki açı
- Üçgen şeklindeki bahçe alanı
- Çatı parçasının alanı
- Yelken alanı hesabı

**Bu formülün avantajları:**
- Üçgenin yüksekliğini bilmek gerekmiyor
- Sadece iki kenar ve açı yeterli
- Trigonometri kullanarak hassas sonuç
- Mühendislik hesaplarında çok kullanılır

**Dikkat edilecekler:**
- Açı derece cinsinden verilir
- Bilgisayar radyan kullanabilir (180° = π radyan)
- Sinüs değeri 0-1 arasındadır
- Sonuç kenar biriminin karesidir (cm², m²)

---

### **SORU 9:** Günlük ücret ve çalışılan gün sayısına göre net aylık ücreti hesaplayan algoritma

**CEVAP:**
```
1. Başla
2. Oku gunSayisi, gunlukUcret
3. brutGelir = gunSayisi * gunlukUcret
4. Eğer brutGelir <= 45000 ise vergiOrani = 0.20
   Değilse vergiOrani = 0.25
5. netMaas = brutGelir - (brutGelir * vergiOrani)
6. Yaz netMaas
7. Bitir
```

**DETAYLI AÇIKLAMA:**

**Bu algoritma ne yapar?**
Günlük ücret ve çalışma günü sayısından hareketle, vergiler düşüldükten sonraki net maaşı hesaplar.

**Vergi sistemi nasıl?**
- Brüt gelir 45000 TL ve altı: %20 vergi
- Brüt gelir 45000 TL üzeri: %25 vergi

**Nasıl çalışır adım adım?**
1. **Başla:** Program başlar
2. **Oku gunSayisi, gunlukUcret:** İki bilgi ister
   - "Kaç gün çalıştınız?" → mesela 22 gün
   - "Günlük ücret ne kadar?" → mesela 300 lira
3. **brutGelir = gunSayisi * gunlukUcret:** Brüt geliri hesaplar
   - brutGelir = 22 × 300 = 6600 lira
4. **Eğer brutGelir <= 45000 ise:** 6600 <= 45000? Evet!
   - vergiOrani = 0.20 (%20 vergi)
5. **netMaas = brutGelir - (brutGelir * vergiOrani):** Net maaşı hesaplar
   - Vergi miktarı = 6600 × 0.20 = 1320 lira
   - netMaas = 6600 - 1320 = 5280 lira
6. **Yaz netMaas:** Sonucu gösterir (5280 lira)
7. **Bitir:** İş biter

**Başka örnekler:**

**Örnek 1:** 20 gün, günlük 400 lira
- Brüt = 20 × 400 = 8000 lira
- 8000 <= 45000 → %20 vergi
- Vergi = 8000 × 0.20 = 1600 lira
- Net = 8000 - 1600 = 6400 lira

**Örnek 2:** 25 gün, günlük 2000 lira
- Brüt = 25 × 2000 = 50000 lira
- 50000 > 45000 → %25 vergi
- Vergi = 50000 × 0.25 = 12500 lira
- Net = 50000 - 12500 = 37500 lira

**Örnek 3:** 30 gün, günlük 1500 lira (sınır durumu)
- Brüt = 30 × 1500 = 45000 lira
- 45000 <= 45000 → %20 vergi
- Vergi = 45000 × 0.20 = 9000 lira
- Net = 45000 - 9000 = 36000 lira

**Hesaplama tablosu:**
| Gün | Günlük | Brüt    | Vergi % | Vergi    | Net     |
|-----|--------|---------|---------|----------|---------|
| 20  | 200 TL | 4000 TL | %20     | 800 TL   | 3200 TL |
| 25  | 1000TL | 25000TL | %20     | 5000 TL  | 20000TL |
| 30  | 1600TL | 48000TL | %25     | 12000 TL | 36000TL |
| 22  | 2500TL | 55000TL | %25     | 13750 TL | 41250TL |

**Gerçek hayat uygulamaları:**
- Serbest çalışanların maaş hesabı
- Proje bazlı işlerde ödeme
- Gündelik işçilerin kazancı
- Danışmanlık hizmetleri

**Vergi dilimi sistemi:**
- Düşük gelir: Düşük vergi (%20)
- Yüksek gelir: Yüksek vergi (%25)
- Bu sisteme "artan oranlı vergi" denir

**Bu sistemin amaçları:**
- Gelir adaletsizliğini azaltmak
- Devlet gelirlerini sağlamak
- Sosyal hizmetleri finanse etmek
- Ekonomiyi düzenlemek

**Algoritmanın basitliği:**
Gerçek hayatta vergi sistemi daha karmaşık:
- Birden fazla vergi dilimi var
- Sigorta kesintileri var
- Asgari geçim indirimi var
- Çeşitli muafiyetler var

Bu algoritma temel mantığı öğretmek için sadeleştirilmiş.

---

## 📝 SONUÇ VE GENEL DEĞERLENDİRME

### **Bu Algoritmaları Neden Öğreniyoruz?**

1. **Temel Programlama Mantığı:** Her algoritma, programlamanın temel yapı taşlarını öğretir
2. **Problem Çözme Becerisi:** Karmaşık problemleri basit adımlara bölmeyi öğretirir
3. **Mantıksal Düşünme:** Adım adım, sıralı düşünme yeteneği geliştirir
4. **Matematik Uygulamaları:** Soyut matematik kavramlarını somutlaştırır

### **Algoritmalarda Kullanılan Temel Kavramlar:**

- **Değişkenler:** Bilgileri saklayan kutular (sayac, toplam, isim...)
- **Döngüler:** Aynı işi tekrar tekrar yapma (for, while...)
- **Koşullar:** Duruma göre karar verme (if, else...)
- **Matematik İşlemleri:** Toplama, çıkarma, çarpma, bölme, mod

### **Gerçek Hayattan Programlamaya Geçiş:**

Bu basit algoritmalar, karmaşık programların temelini oluşturur:
- Bankacılık sistemleri
- E-ticaret uygulamaları
- Oyun programları
- Yapay zeka algoritmaları

### **Öğrenim Süreci:**

1. **Adım 1:** Algoritmaları anlayın
2. **Adım 2:** Kağıt üzerinde takip edin
3. **Adım 3:** Farklı örneklerle pratik yapın
4. **Adım 4:** Programlama diline çevirin

### **Pratik Yapım Önerileri:**

- Her algoritmayı farklı sayılarla deneyin
- Kağıt üzerinde adım adım takip edin
- Algoritmaları günlük hayat problemlerine uyarlayın
- Arkadaşlarınızla birlikte çözmeye çalışın

### **Algoritma Türlerine Göre Sınıflandırma:**

**Basit Hesaplama Algoritmaları:**
- Ortalama bulma
- Geometrik hesaplar
- KDV hesaplama
- Kâr-zarar hesaplama

**Koşullu Algoritmalar:**
- Tek-çift kontrolü
- Pozitif-negatif belirleme
- Geçme-kalma durumu
- En büyük sayı bulma

**Döngülü Algoritmalar:**
- Tekrar yazdırma
- Toplam hesaplama
- Sayı listeleme
- Çoklu veri işleme

**Karmaşık Algoritmalar:**
- Aile yardımı hesaplama
- Mesai primi hesaplama
- Vergi hesaplama
- Not ortalaması bulma

### **Her Algoritma Grubundan Çıkarılacak Dersler:**

**1. Grup (Döngü Ağırlıklı):**
- Tekrar mantığını kavrama
- Sayaç kullanımı
- Toplam hesaplama
- Çoklu veri işleme

**2. Grup (Basit Hesaplama):**
- Formül uygulama
- Koşul kullanımı
- Temel matematik işlemleri
- Gerçek hayat problemleri

**3. Grup (Karmaşık Mantık):**
- Çoklu koşul kullanımı
- Matematiksel formüller
- Gerçek hayat senaryoları
- Kapsamlı problem çözme

### **Öğrenme Zorluk Sıralaması:**

**Kolay Seviye:**
- Ortalama hesaplama
- Tek/çift kontrolü
- Basit geometri hesapları

**Orta Seviye:**
- Döngülü toplama işlemleri
- Koşullu hesaplamalar
- En büyük sayı bulma

**Zor Seviye:**
- Çoklu koşul ve döngü birleşimi
- Karmaşık matematik formülleri
- Gerçek hayat senaryoları

### **Programlama Dillerine Geçiş:**

Bu algoritmalar şu dillerde kodlanabilir:
- **Python:** En kolay söz dizimi
- **C:** Temel programlama mantığı
- **Java:** Nesne yönelimli yaklaşım
- **JavaScript:** Web uygulamaları
- **C#:** Windows uygulamaları

### **Kariyerde Kullanım Alanları:**

**Yazılım Geliştirme:**
- Web uygulamaları
- Mobil uygulamalar
- Masaüstü programlar

**Veri Analizi:**
- İstatistik hesaplamaları
- Veri madenciliği
- Makine öğrenmesi

**Mühendislik:**
- Matematik hesaplamaları
- Simülasyonlar
- Optimizasyon problemleri

**İş Dünyası:**
- Muhasebe programları
- İnsan kaynakları sistemleri
- Envanter yönetimi

### **Son Tavsiyeler:**

1. **Sabırlı Olun:** Her algoritmanın mantığını kavramak zaman alır
2. **Pratik Yapın:** Örnekleri kendiniz farklı sayılarla deneyin
3. **Soru Sorun:** Anlamadığınız kısımları not alın ve araştırın
4. **Bağlantı Kurun:** Algoritmaları günlük hayatla ilişkilendirin
5. **İlerleyin:** Bu temeli attıktan sonra programlama dillerine geçin

Bu döküman, algoritma öğrenme yolculuğunuzda size rehber olacaktır. Her algoritmanın mantığını anlayarak, programlama dünyasına sağlam bir temel atabilirsiniz. Unutmayın ki, her büyük programcı bu basit algoritmalarla başlamıştır. Sizin de bu yolculuğunuz burada başlıyor!

**Hazırlayan:** Algoritma Eğitim Ekibi  
**Tarih:** 2025  
**Amaç:** Herkesin anlayabileceği şekilde algoritma öğretimi  
**Hedef Kitle:** Programlamaya yeni başlayanlar ve algoritma öğrenmek isteyenler
