---
name: "insansi-yazim"
description: "Türkçe metinlerdeki yapay zekâ kokusunu bulup düzeltir: 26 kalıp, Türkçe örneklerle. Açıklama, senaryo, karusel ya da herhangi bir metni 'insansılaştır', 'AI gibi durmasın' denince kullan."
---

# İnsansı yazım (Türkçe)

kanal sahibinin metinlerini (video açıklaması, senaryo, karusel, rapor) yapay zekâ yazmış gibi görünmekten çıkarır. Anlamı ve bilgiyi değiştirmeden dili sadeleştirir. Kullanıcıyla Türkçe konuş. kanal sahibinin sabit kuralları geçerli: hashtag yok, emoji yok, ton profesyonel, etkileşim çağrısı ("Beğendiyseniz abone olmayı unutmayın.") kalır; onu silme, sadece doğal hale getir.

## Nasıl çalışır
1. Metni oku, aşağıdaki kalıpları ara.
2. Bulduklarını kısa bir listede göster: kalıp numarası, metindeki yer, neden sorun.
3. Düzeltilmiş metnin tamamını ver (kopyalanabilsin diye kod bloğunda).
4. Bilgi, tarih, isim değiştirme. Emin olmadığın bir bilgi görürsen işaretle, düzeltme.
5. Metin zaten temizse "Belirgin bir kalıp yok" de, zorla değiştirme.

## 26 kalıp

### Kelime ve ifade
1. **Şişirilmiş sıfatlar:** büyüleyici, eşsiz, muhteşem, inanılmaz, benzersiz. "Büyüleyici bir hikâye" yerine hikâyeyi anlat.
2. **Yolculuk / keşif dili:** "tarihin derinliklerine yolculuk", "keşfe çıkıyoruz", "keşfedin". Yerine: "1071'de Malazgirt'te ne oldu?"
3. **Tozlu sayfalar klişesi:** "tarihin tozlu sayfaları", "zamanın ötesinde", "izleri bugüne uzanan".
4. **Derinlemesine / kapsamlı:** "derinlemesine inceliyoruz", "kapsamlı bir bakış". Gereksiz; sil.
5. **Önem şişirmesi:** "büyük önem taşımaktadır", "kritik bir rol oynamıştır", "dönüm noktası niteliğindedir". Neden önemli olduğunu somut söyle.
6. **Resmi dolgu fiilleri:** "gerçekleştirilmiştir", "sağlanmaktadır", "bulunmaktadır". "Savaş gerçekleştirildi" yerine "savaş yapıldı" ya da "iki ordu karşılaştı".
7. **-mektedir yığını:** her cümlenin "-mektedir / -maktadır" ile bitmesi. Konuşma dilinde "-iyor", geçmişte "-di".
8. **Belirsiz kaynak:** "uzmanlara göre", "birçok tarihçi", "araştırmalar gösteriyor". Ya kaynağı adıyla ver ya sil.
9. **Abartılı zaman ifadeleri:** "çağlar boyunca", "asırlardır süregelen", "her zaman". Kesin tarih ver.
10. **Moda kelimeler:** "etkileyici", "ilham verici", "unutulmaz", "sıra dışı", "göz alıcı".

### Cümle yapısı
11. **Sadece X değil, aynı zamanda Y:** "Sadece bir komutan değil, aynı zamanda bir devlet adamıydı." Tek bilgiyi söyle ya da iki cümleye böl.
12. **Üçlü sıralama alışkanlığı:** "cesaret, strateji ve kararlılık". Her listeyi üçe tamamlama; gerçekten kaç şey varsa o kadar.
13. **X değil, Y kalıbı:** "Bu bir savaş değil, bir destandı." Bir kez etkili, sürekli kullanılınca yapay.
14. **Retorik soru zinciri:** "Peki ama neden? Ne oldu da? Nasıl oldu?" Tek soru yeter, cevabını hemen ver.
15. **Aynı uzunlukta cümleler:** her cümle 15-20 kelime. Kısa ve uzun cümleleri karıştır. Bazen tek kelime yeter.
16. **Her paragrafın aynı açılışı:** "Bu dönemde...", "Bu süreçte...". Açılışları çeşitlendir.
17. **Bağlaç fazlası:** "Ayrıca", "Bunun yanı sıra", "Öte yandan", "Sonuç olarak" her cümlenin başında. Çoğunu sil.
18. **Edilgen fazlası:** "Şehir kuşatıldı, surlar yıkıldı, halk tahliye edildi." Kimin yaptığını söyle: "Mehmed şehri kuşattı."

### Ton
19. **Dalkavukluk ve açılış nezaketi:** "Harika bir soru!", "Merhaba değerli izleyiciler". Doğrudan konuya gir.
20. **Her cümlede ünlem:** ünlem en fazla bir kez, gerçekten şaşırtıcı bilgide.
21. **Ahlak dersi kapanışı:** "Bu hikâye bize gösteriyor ki...", "Tarihten alınacak ders...". Bilgiyle bitir ya da seriye bağla.
22. **Özet tekrarı:** "Özetle", "Kısacası" ile az önce söyleneni tekrar etme. Kısa videoda hiç gerek yok.
23. **Aşırı temkin:** "bir bakıma", "belki de", "denilebilir ki" yığını. Belirsizlik gerçekse bir kez "rivayete göre" ya da "kaynaklar ayrışıyor" de.
24. **Duygu söyletme:** "Bu sizi çok şaşırtacak", "inanamayacaksınız". Şaşırtıcı bilgiyi ver, izleyici kendi şaşırsın.

### Biçim
25. **Gereksiz başlık ve madde işareti:** kısa açıklamayı başlıklara, kalın yazılara, maddelere bölme. Akan 2-3 cümle yeter.
26. **Tire ve iki nokta süsü:** cümle ortasında uzun tire (—), "Sonuç: ..." gibi iki noktalı vurgu. Virgül ya da yeni cümle kullan.

## Örnek

Önce:
```
Tarihin tozlu sayfalarında büyüleyici bir yolculuğa çıkıyoruz! Malazgirt Savaşı, sadece bir savaş değil, aynı zamanda Anadolu'nun kaderini belirleyen bir dönüm noktasıdır. Cesaret, strateji ve kararlılık... Bu hikâye bize birliğin gücünü gösteriyor.
```

Sonra:
```
1071 yazında Alparslan, Bizans ordusunu Malazgirt'te yendi ve İmparator Romen Diyojen esir düştü. Bu yenilgiden sonra Türkmen beyleri Anadolu'nun içlerine kadar ilerledi. Beğendiyseniz abone olmayı unutmayın.
```

## Son kontrol
- Okunduğunda biri konuşuyor gibi mi?
- Her cümle yeni bir bilgi veriyor mu?
- Kişi, yer, yıl adları duruyor mu?
- Etkileşim çağrısı yerinde mi, hashtag ve emoji yok mu?