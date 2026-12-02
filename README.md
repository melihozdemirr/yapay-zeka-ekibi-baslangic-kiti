# Yapay zekâ ekibi başlangıç kiti

Bu kit, Claude Code ile kendi yapay zekâ ekibini kurman için hazırlandı. İçindeki ajanlar **boş**: hiçbiri senin işini bilmiyor. Her biri ilk açıldığında seninle bir işe alım görüşmesi yapıyor. Sana sorular soruyor, cevaplarınla kendi iş tanımını yazıyor ve öyle işe başlıyor.

## Neye ihtiyacın var?
- Ücretli bir Claude planı (Pro ile başlayabilirsin).
- Claude masaüstü uygulaması. İçindeki **Code** sekmesini kullanacağız. Terminal ya da kod bilgisi gerekmiyor.

## İlk ajanını işe al (10 dakika)
1. Masaüstünde **Ajanlarım** diye bir klasör aç.
2. Bu kitteki `ajanlar/01-senarist` klasörünü Ajanlarım'ın içine kopyala.
3. Claude uygulamasında **Code** sekmesine gir, **01-senarist** klasörünü seç.
4. İlk mesaj olarak sadece şunu yaz: **"Merhaba, işe alım görüşmemizi yapalım."**
5. Ajan sana tek tek soru soracak. Kısa ve dürüst cevap ver. Sonunda iş tanımını gösterecek, onaylarsan kendi dosyasına yazacak.
6. Ajanın önerdiği küçük deneme işini ver. Beğenmediğin her şeyi söyle ve sonuna ekle: **"Bunu kurallarına yaz."**

## Sonra ne yapmalı?
- İlk ajan işe yarıyorsa ikincisini al. Önerim Metin Editörü (`02-metin-editoru`).
- Ajanlar birbirleriyle konuşmaz. Biri işini bitirip dosyayı bir klasöre bırakır, diğeri oradan devam eder.
- Birkaç ajanın olunca `00-genel-mudur` ile işleri dağıtan bir yönetici ekleyebilirsin.
- Hepsini tek ekrandan yönetmek istersen `ofis kurulumu.md` dosyasına bak.

## Model seçimi
- **Haiku:** hızlı ve hafif. Metin düzeltme, rapor, plan gibi dar işler.
- **Sonnet:** çoğu işin modeli. Senaryo, tasarım, kurgu.
- **Opus:** en güçlüsü. Zor ve uzun işler. Limitini hızlı bitirir, her işe verme.

Her ajanın dosyasının en üstünde önerilen model yazıyor. Code sekmesinde sohbet kutusunun yanından modeli seçebilirsin.

## Skill'ler
Skill, bir işin nasıl yapılacağını anlatan hazır bir el kitabı. `skill-onerileri.md` dosyasında hangi ajana hangi skill'in yakıştığı ve nereden kurulacağı yazıyor. Bu kitte bir tane hazır skill var: `skills/insansi-yazim` (Türkçe metinlerdeki yapay zekâ kokusunu temizler).

Skill kurmak için klasörü kullanıcı klasöründeki `.claude/skills/` altına kopyala.
- Windows: `C:\Users\<kullanıcı adın>\.claude\skills\`
- Mac: `~/.claude/skills/`

## Güvenlik
- Tanımadığın bir yerden skill indirme. İndirdiğini kurmadan önce Claude'a sor: "Bu dosya ne yapıyor, bilgisayarıma zararı olur mu?"
- Şifreni ve API anahtarlarını hiçbir ajan dosyasına yazma.
- Ajanlarına paylaşma, silme, mesaj gönderme yetkisi verme. Son karar hep sende olsun.

Takıldığın yerde hata mesajını kopyala, Claude'a yapıştır ve "bunu düzelt" de.

---

## İndirme
Sağ üstteki yeşil **Code** düğmesine bas, **Download ZIP** de. İndirdiğin zip'i aç, gerisi yukarıda.

Bu kit zamanlık YouTube kanalındaki "Claude Code ile kendi yapay zekâ ekibini kur" serisi için hazırlandı.
