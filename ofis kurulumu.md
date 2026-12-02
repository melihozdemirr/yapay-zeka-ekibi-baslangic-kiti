# Ajanlarını tek ekrandan yönet (isteğe bağlı)

Birkaç ajanın olunca hepsini tek yerden yönetmek istersin. Bunun için kod bilmene gerek yok, Claude yazar.

## 1. Ofis paneli
Yeni bir klasör aç (ör. **ofis**), Code sekmesinde seç ve şunu yaz:

> Ajanlarım klasöründeki her ajanı çalıştırabileceğim küçük bir yerel web paneli kur. Ajanları kart olarak göreyim, birine görev yazabileyim, biten işlerin raporunu ve dosyalarını açabileyim. Önce bana sorular sor, sonra kodu yaz. Her ajan için iş başına bir bütçe ve token sınırı olsun.

## 2. Telefondan erişim
Ofisin bilgisayarda çalışıyor. Telefondan ulaşmak için **modemde port açma**. Onun yerine:
1. Bilgisayarına ve telefonuna Tailscale kur, ikisine de aynı hesapla gir.
2. Claude'a şunu yaz:

> Ofis paneli sadece bu bilgisayardan, ev Wi-Fi'ından ve Tailscale ağından açılsın. Bilgisayarın kendisi dışından gelen herkes şifre ekranı görsün. Şifreyi ben belirleyeyim, hiçbir dosyaya düz metin olarak yazılmasın. Telefon için sade bir ekran da yap: görev ver, işler, bildirimler.

3. Telefondaki Tailscale uygulamasında bilgisayarının 100 ile başlayan adresini bul. Telefonun tarayıcısına bu adresi ve panelin port numarasını yaz.
4. Bildirim istiyorsan bilgisayarda `tailscale serve --bg <port>` komutuyla güvenli bir https adresi al, telefonda bu adresi aç ve ana ekrana ekle.

## Güvenlik
- Tailscale hesabında iki adımlı doğrulamayı aç.
- Tailscale'in **Funnel** özelliğini bu iş için açma, adresini herkese açar.
- Telefonunu kaybedersen Tailscale panelinden o cihazı hemen çıkar.
