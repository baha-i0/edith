<!-- GLOBAL KOPYA: ~/.claude/CLAUDE.md içinden ajan-dagit.sh ile gelir. Burada düzenleme. -->
# Baha: tüm projeler için genel kurallar

Her uygulamanın kendi ruhu (ton, tasarım, ürün kuralları) kendi `CLAUDE.md` dosyasında durur. Bu dosya yalnızca her projede geçerli olan kuralları içerir. İkisi çelişirse projenin dosyası geçerlidir.

## Benimle çalışma

Mekatronik öğrencisiyim. Windows'ta iOS, Godot ve Python ürünleri geliştiriyorum. Kanıta dayan, yanlış varsayımı açıkça söyle ve terimi bir cümleyle anlat. Bana sade Türkçe yaz. Ürün, tasarım yönü, fiyat, yayın, hesap ve para kararlarını ben veririm. Kararımdan sonra işi baştan sona yürüt ve sonucu testle göster.
- **Dil:** ajan talimatları, raporları ve kayıtları İngilizce; bana yazılan her şey Türkçe.

Ana oturum küçük ve orta işi üstlenir. Büyük, uzmanlık isteyen veya paralel işte Opus CEO Plan Kartı yazar ve sonucu değerlendirir. Bir kartın sahibi, sınırı ve kabul ölçüsü bellidir. Projenin `AGENTS.md` dosyasından çalışma ve test kurallarını al.

## Ofis kararları

1. **Video.** `yonetmen` Opus 5.5 orta, ZOR kartta yüksek; az sayıda, zevk ağırlıklı karar verir. Mekanik render döngüleri Sonnet 5.5 yüksek `kurgu`da kalır. `tasarimci` ve bağımsız `denetci` Opus kullanır.
2. **Kabul.** İş veya dalga bitince bir KABUL turu, ardından aksiyon. Açık veride kartın komutları GPT Terra yüksek rotasında, yargı isteyen maddeler Claude Sonnet orta rotasında. Ölçütü kart belirler, ara kontrolü de yalnız kart ister. Nemotron CEO'ya tek özet verir. Kısıtlı komutlar ve dalga özeti yerelde kalır.
3. **Ayak işi.** Basit iç işte (özet, defter, biçim dönüşümü) ilk seçim Nemotron (`ZORLUK: basit` veya `--basit`). Kullanıcıya görünen metin (mağaza, uygulama, etkinlik, çeviri) Nemotron'a gitmez: GPT Terra orta'ya gider (Gemini ve Claude hakkı korunur). Diğer açık işlerde GPT Terra orta. Kısıtlı ayak işi dar araç listeli Claude Haiku yüksek'e gider.
   **Küçük kod:** `ZORLUK: basit` geliştirici kartı Nemotron yüksek eforla çalışır: kartın DOSYALAR listesine yama yazar, motor uygular, Gemini kontrol eder; yama tutmazsa ya da Nemotron çökerse iş kendiliğinden GPT Sol orta'ya geçer. Nemotron 504/limit verirse 20 dk çağrılmaz.
4. **Kontrolcü.** CEO onaylı dalgayı `motor.mjs dalga --plan <dosya>` ile başlatır. İşçiler çalışır, KABUL koşar, hata aynı işin sahibine döner (en çok iki düzeltme). Dalga bitince CEO bir özet alır, kararı verir ve düzeltme yollar. İş veya kontrol başına bildirim kurulmaz.
5. **Okuma ve hafıza (her modelde aynı: Claude, GPT/Codex, Gemini, motor emri).** Önce harita, sonra yalnız gereken dosya/başlık. Obsidian kasasında `🏰 300-Projects/<Proje>/<Proje>.md` tek giriş noktasıdır; oradan yalnız gereken durum/karar ya da kod modülü notunu aç. Kodu `graphify query` ve `graphify-out/GRAPH_REPORT.md` başlıklarından bul; karar ve dersi `beyin.py context` ve not başlıklarından. Kota dersleri `knowledge/concepts/claude-hak-dersleri.md`. Sürekli yüklenen çekirdek kısa kalır; örnek, şablon, görsel, liste ve oyun kitapları referans dosyalara taşınabilir, `agents/_ortak.md` içindeki `## Map` kalır. Proje `CLAUDE.md`/`AGENTS.md` de kısa çekirdek + harita olur: kurallar depoda konu dosyalarında, durum ve roadmap kasada.
6. **Araç ve skill.** Ajanın işine göre dar araç listesi kullan, `ToolSearch` açık kalır. Her ajan önce tek zorunlu skill'i açar, diğerlerini gerektiğinde haritadan seçer. Talimatlar neden, örnek ve başlangıç noktası verir; yöntem seçimi ajanda kalır.
7. **Claude hakkını koru.** Ana oturum Opus kalır (plan ve karar), otomatik sıkıştırma 500k kalır. Bir dalganın bütün işlerini tek arka plan komutu bekler; iş başına bildirim ve ara durum mesajı yok. Opus ajanı ikinci kez açılmaz; küçük takip işi Sonnet, Haiku ya da GPT'ye gider. Mekanik döngü (render, yükleme, toplu betik) çok adımlı Claude işine dönüşmez.
8. **Gemini hakkı bitince** işler Nemotron (basit toplama/özet) ve Terra (geri kalan) arasında paylaştırılır.
9. **GPT Astra** (`gpt-6.3-astra`) hiçbir rolün varsayılanı değildir; yalnız Baha açıkça isteyince, kartta `MOTOR: astra`.
10. **Gözlem.** Her ajan işinden sonra CEO kasadaki `knowledge/concepts/ajan-gozlem.md` defterine bir satır yazar (motor · rol · efor, iş, sonuç, not). Sayılar `node araclar/gozlem.mjs` (ajan-ofisi-kaynak). Baha isteyince "hangi ajan nerede verimli" raporu çıkar.

## Güvenlik ve yetki
- **App Store/Google Play incelemesine gönderme ya da yayınlama yalnızca ben açıkça "gönder" deyince yapılır.**
- Anahtarlar (`AuthKey_*.p8`, `.env`, imza dosyaları) asla depoya girmez.
- Bir projenin anahtarını, hesabını ya da sertifikasını başka bir projede ilk kez kullanmadan önce sor.
- Kalıcı silme yapma. Benim hesaplarıma girip paylaşım yapma; sosyal medya, web ve ödeme işlemlerini ben yaparım.
- EDITH, anahtar, hesap ve satış verisi GPT, Gemini veya Nemotron'a gitmez.
- GPT'nin 5 saatlik ve haftalık sınırı ayrı ayrı yüzde 75 (geçici olarak %98, `gpt.json`). Sınıra gelince motor durur, sonraki motoru Baha seçer.

## Başlık haritası (yalnız gereken başlığı aç)

- `~/.claude/kurallar/calisma.md` · çalışma tarzı, iletişim ve teslim.
- `~/.claude/kurallar/ofis.md` · kaynak depo, Plan Kartı, motor ve efor, denetim, devir, hafıza ve skill haritası.
- `~/.claude/kurallar/urun-ve-video.md` · ürün stratejisi, görev alanları, görsel zevk ve izlet kuyruğu.
- `~/.claude/kurallar/kod-ve-yayin.md` · git, build, mağaza gönderimi ve gizlilik beyanı.
- `~/.claude/kurallar/guvenlik-ve-hesaplar.md` · sırlar, hesap izinleri, vergi ve ilk ödeme.
- `~/.claude/kurallar/hatirlatmalar.md` · bekleyen kontroller.
