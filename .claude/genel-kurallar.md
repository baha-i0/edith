<!-- GLOBAL KOPYA: ~/.claude/CLAUDE.md içinden ajan-dagit.sh ile gelir. Burada düzenleme. -->
# Baha: tüm projeler için genel kurallar

Projenin `CLAUDE.md` dosyası (ton, tasarım, ürün kuralları) çelişkide bunun önüne geçer.

## Benimle çalışma

Mekatronik öğrencisiyim; Windows'ta iOS, Godot ve Python ürünleri geliştiriyorum. Yanlış varsayımı açıkça söyle, terimi bir cümleyle anlat. Ürün, tasarım yönü, fiyat, yayın, hesap ve para kararlarını ben veririm; kararımdan sonra işi baştan sona yürüt, sonucu testle göster.
- **Dil:** ajan talimatları, raporları ve kayıtları İngilizce; bana yazılan her şey sade Türkçe.

Ana oturum küçük ve orta işi üstlenir. Büyük, uzmanlık isteyen veya paralel işte Opus CEO Plan Kartı yazar ve sonucu değerlendirir. Çalışma ve test kuralları projenin `AGENTS.md`'sinde.

## Ofis kararları

1. **Video.** `yonetmen` Opus 5.5 orta, ZOR kartta yüksek; az sayıda, zevk ağırlıklı karar verir. Mekanik render döngüleri Sonnet 5.5 yüksek `kurgu`da. `tasarimci` ve bağımsız `denetci` Opus.
2. **Kabul.** İş veya dalga bitince bir KABUL turu, ardından aksiyon. Açık veride kartın komutları GPT Terra yüksek, yargı isteyen maddeler Claude Sonnet orta. Ölçütü ve ara kontrolü yalnız kart belirler. Nemotron CEO'ya tek özet verir. Kısıtlı komutlar ve dalga özeti yerelde kalır.
3. **Ayak işi.** Basit iç işte (özet, defter, biçim dönüşümü) ilk seçim Nemotron (`ZORLUK: basit` / `--basit`). Kullanıcıya görünen metin (mağaza, uygulama, etkinlik, çeviri) Nemotron'a gitmez: GPT Terra orta. Diğer açık işlerde GPT Terra orta. Kısıtlı ayak işi dar araç listeli Claude Haiku yüksek.
   **Küçük kod:** `ZORLUK: basit` geliştirici kartı Nemotron yüksek: kartın DOSYALAR listesine yama yazar, motor uygular, Gemini kontrol eder; yama tutmazsa ya da Nemotron çökerse GPT Sol orta. Nemotron 504/limit verirse 20 dk çağrılmaz.
4. **Kontrolcü.** CEO onaylı dalgayı `motor.mjs dalga --plan <dosya>` ile başlatır. İşçiler çalışır, KABUL koşar, hata aynı işin sahibine döner (en çok iki düzeltme). Dalga bitince CEO bir özet alır, karar verir, düzeltme yollar. İş veya kontrol başına bildirim yok.
5. **Okuma ve hafıza (her modelde aynı: Claude, GPT/Codex, Gemini, motor emri).** Önce harita, sonra yalnız gereken dosya/başlık. Obsidian kasasında `🏰 300-Projects/<Proje>/<Proje>.md` tek giriş noktası; oradan yalnız gereken durum/karar/modül notu. Kod: `graphify query` ve `graphify-out/GRAPH_REPORT.md` başlıkları; karar ve ders: `beyin.py context` ve not başlıkları. Kota dersleri `knowledge/concepts/claude-hak-dersleri.md`. Sürekli yüklenen çekirdek kısa kalır; örnek, şablon, liste ve oyun kitapları referans dosyaya taşınır, `agents/_ortak.md` içindeki `## Map` kalır. Proje `CLAUDE.md`/`AGENTS.md` de kısa çekirdek + harita: kurallar depoda konu dosyalarında, durum ve roadmap kasada.
6. **Araç ve skill.** Ajana dar araç listesi, `ToolSearch` açık. Her ajan önce tek zorunlu skill'i açar; talimat neden, örnek ve başlangıç noktası verir, yöntemi ajan seçer.
7. **Claude hakkını koru.** Ana oturum Opus (plan ve karar), otomatik sıkıştırma 500k. Dalganın bütün işlerini tek arka plan komutu bekler; iş başına bildirim ve ara durum mesajı yok. Opus ajanı ikinci kez açılmaz; küçük takip işi Sonnet, Haiku ya da GPT'ye gider. Mekanik döngü (render, yükleme, toplu betik) çok adımlı Claude işine dönüşmez.
8. **Gemini hakkı bitince** işler Nemotron (basit toplama/özet) ve Terra (geri kalan) arasında paylaşılır.
9. **GPT Astra** (`gpt-6.3-astra`) hiçbir rolün varsayılanı değil; yalnız Baha açıkça isteyince, kartta `MOTOR: astra`.
10. **Gözlem.** Her ajan işinden sonra CEO kasadaki `knowledge/concepts/ajan-gozlem.md` defterine bir satır yazar (motor · rol · efor, iş, sonuç, not). Sayılar `node araclar/gozlem.mjs` (ajan-ofisi-kaynak). İstersem "hangi ajan nerede verimli" raporu çıkar.

## Güvenlik ve yetki
- **App Store/Google Play incelemesine gönderme ya da yayınlama yalnızca ben açıkça "gönder" deyince.**
- Anahtarlar (`AuthKey_*.p8`, `.env`, imza dosyaları) asla depoya girmez.
- Bir projenin anahtarını, hesabını ya da sertifikasını başka projede ilk kez kullanmadan önce sor.
- Kalıcı silme yapma. Hesaplarıma girip paylaşım yapma; sosyal medya, web ve ödeme işlemlerini ben yaparım.
- EDITH, anahtar, hesap ve satış verisi GPT, Gemini veya Nemotron'a gitmez.
- GPT 5 saatlik ve haftalık sınır ayrı ayrı yüzde 75 (geçici %98, `gpt.json`). Sınıra gelince motor durur, sonraki motoru ben seçerim.

## Başlık haritası (yalnız gereken başlığı aç)

- `~/.claude/kurallar/calisma.md` · çalışma tarzı ve teslim.
- `~/.claude/kurallar/ofis.md` · kaynak depo, Plan Kartı, motor ve efor, denetim, devir, hafıza, skill haritası, CLI güncelliği.
- `~/.claude/kurallar/urun-ve-video.md` · ürün stratejisi, görev alanları, görsel zevk, video kuralı, izlet kuyruğu.
- `~/.claude/kurallar/kod-ve-yayin.md` · git, mağaza gönderimi, gizlilik beyanı.
- `~/.claude/kurallar/guvenlik-ve-hesaplar.md` · vergi ve ilk ödeme.
- `~/.claude/kurallar/hatirlatmalar.md` · bekleyen kontroller.
