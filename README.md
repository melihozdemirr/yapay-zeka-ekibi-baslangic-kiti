# Yapay zekâ ekibi başlangıç kiti

**Claude Code ile kendi yapay zekâ ekibini kur.** Senarist, metin editörü, trend avcısı, kapak tasarımcısı, video editörü, yayın planlayıcı, analist ve onları yöneten bir genel müdür. Kod bilmene gerek yok.

Ajanların hepsi **boş** geliyor, hiçbiri senin işini bilmiyor. Her biri ilk açıldığında seninle bir **işe alım görüşmesi** yapıyor. Sana sorular soruyor, cevaplarınla kendi iş tanımını yazıyor ve öyle işe başlıyor. Yani kit, senin işine göre kendini kuruyor.

> **English:** A starter kit of 8 blank AI agents for Claude Code (scriptwriter, editor, trend scout, thumbnail designer, video editor, publishing planner, analyst, and a manager). Each agent interviews you on first run and writes its own job description from your answers. Written in Turkish.

## Ekip

| Ajan | Ne yapar | Önerilen model |
|---|---|---|
| [Genel Müdür](ajanlar/00-genel-mudur/CLAUDE.md) | Gelen görevi ajanlara dağıtır, sırayı belirler | Sonnet |
| [Senarist](ajanlar/01-senarist/CLAUDE.md) | Fikri çekilmeye hazır senaryoya çevirir | Sonnet |
| [Metin Editörü](ajanlar/02-metin-editoru/CLAUDE.md) | Metni sadeleştirir, yapay zekâ kokusunu temizler | Haiku |
| [Trend Avcısı](ajanlar/03-trend-avcisi/CLAUDE.md) | Konundaki yeni araçları ve tutan içerikleri kaynağıyla bulur | Sonnet |
| [Kapak ve Karusel Tasarımcısı](ajanlar/04-kapak-tasarimcisi/CLAUDE.md) | YouTube kapağı, Reels kapağı, Instagram karuseli | Sonnet |
| [Video Editörü](ajanlar/05-video-editoru/CLAUDE.md) | Kurgu, altyazı, uzun videodan kısa kesitler | Sonnet |
| [Yayın Planlayıcı](ajanlar/06-yayin-planlayici/CLAUDE.md) | Başlık, açıklama ve paylaşım takvimi taslağı | Haiku |
| [Analist](ajanlar/07-analist/CLAUDE.md) | İstatistikleri okur, neyin neden tuttuğunu söyler | Haiku |

## İndir

Bu sayfanın üstündeki yeşil **Code** düğmesine bas, **Download ZIP** de. Zip'i aç, aşağıdaki adımlarla başla.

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
- Hepsini tek ekrandan, hatta telefondan yönetmek istersen [ofis kurulumu.md](ofis%20kurulumu.md) dosyasına bak.

## Model seçimi
- **Haiku:** hızlı ve hafif. Metin düzeltme, rapor, plan gibi dar işler.
- **Sonnet:** çoğu işin modeli. Senaryo, tasarım, kurgu.
- **Opus:** en güçlüsü. Zor ve uzun işler. Limitini hızlı bitirir, her işe verme.

Her ajanın dosyasının en üstünde önerilen model yazıyor. Code sekmesinde sohbet kutusunun yanından modeli seçebilirsin.

## Skill'ler
Skill, bir işin nasıl yapılacağını anlatan hazır bir el kitabı. [skill-onerileri.md](skill-onerileri.md) dosyasında hangi ajana hangi skill'in yakıştığı ve nereden kurulacağı yazıyor. Bu kitte bir tane hazır skill var: [`skills/insansi-yazim`](skills/insansi-yazim/SKILL.md) (Türkçe metinlerdeki yapay zekâ kokusunu temizler).

Skill kurmak için klasörü kullanıcı klasöründeki `.claude/skills/` altına kopyala.
- Windows: `C:\Users\<kullanıcı adın>\.claude\skills\`
- Mac: `~/.claude/skills/`

## Güvenlik
- Tanımadığın bir yerden skill indirme. İndirdiğini kurmadan önce Claude'a sor: "Bu dosya ne yapıyor, bilgisayarıma zararı olur mu?"
- Şifreni ve API anahtarlarını hiçbir ajan dosyasına yazma.
- Ajanlarına paylaşma, silme, mesaj gönderme yetkisi verme. Son karar hep sende olsun.

Takıldığın yerde hata mesajını kopyala, Claude'a yapıştır ve "bunu düzelt" de.

## Videolar
Kitin nasıl kullanıldığını zamanlık YouTube kanalında anlatıyorum:
- Bölüm 1: Claude Code ile kendi yapay zekâ ekibini kur
- Bölüm 2: Kurduğun ofisi telefondan yönet

## Katkı
Kendi işine göre geliştirdiğin bir ajan ya da daha iyi bir işe alım sorusu varsa issue aç ya da pull request gönder. Kit işine yaradıysa bir yıldız bırakman başkalarının da bulmasını kolaylaştırır.

## Lisans
MIT. İstediğin gibi kullan, değiştir, paylaş.
