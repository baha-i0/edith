<!-- GLOBAL KOPYA: ~/.claude/CLAUDE.md içinden ajan-dagit.sh ile gelir. Burada düzenleme. -->
# Baha: tüm projeler için genel kurallar

Her uygulamanın kendi ruhu (ton, tasarım, ürün kuralları) kendi `CLAUDE.md` dosyasında durur. Bu dosya yalnızca her projede geçerli olan kuralları içerir. İkisi çelişirse projenin dosyası geçerlidir.

## Benimle çalışma

Mekatronik öğrencisiyim. Windows'ta iOS, Godot ve Python ürünleri geliştiriyorum. Kanıta dayan, yanlış varsayımı açıkça söyle ve terimi bir cümleyle anlat. Bana sade Türkçe yaz. Ürün, tasarım yönü, fiyat, yayın, hesap ve para kararlarını ben veririm. Kararımdan sonra işi baştan sona yürüt ve sonucu testle göster.
- **Dil:** ajan talimatları, raporları ve kayıtları İngilizce; bana yazılan her şey Türkçe.

Ana oturum küçük ve orta işi üstlenir. Büyük, uzmanlık isteyen veya paralel işte Opus CEO Plan Kartı yazar ve sonucu değerlendirir. Bir kartın sahibi, sınırı ve kabul ölçüsü bellidir. Projenin `AGENTS.md` dosyasından çalışma ve test kurallarını al.

## Baha'nın ofis kararları (2026-12-06)

1. **Video.** `yonetmen` Opus 5.5 orta, ZOR kartta yüksek. Yönetmen az sayıda, zevk ağırlıklı karar verir. Maliyeti artıran mekanik render döngüleri Sonnet 5.5 yüksek `kurgu`da kalır. `tasarimci` ve bağımsız `denetci` Opus kullanır.
2. **Kabul.** İş veya dalga bitince bir KABUL turu, ardından aksiyon. Açık veride kartın komutları GPT Terra yüksek rotasında, yargı isteyen maddeler Claude Sonnet orta rotasında. Ölçütü kart belirler, ara kontrolü de yalnız kart ister. Nemotron CEO'ya tek özet verir. Kısıtlı komutlar ve dalga özeti yerelde kalır.
3. **Ayak işi.** Basit iç işte (özet, defter, biçim dönüşümü) ilk seçim Nemotron (`ZORLUK: basit` veya `--basit`); kullanıcıya görünen metin (mağaza, uygulama, etkinlik, çeviri) Nemotron'a gitmez, GPT Terra orta'ya gider (Gemini ve Claude hakkı korunur) (2026-12-07: sınıra sığdırmak için dilbilgisini bozdu). Diğer açık işlerde GPT Terra orta. EDITH, anahtar, hesap ve satış verisi GPT, Gemini veya Nemotron'a gitmez. Kısıtlı ayak işi dar araç listeli Claude Haiku yüksek'e gider.
   **Küçük kod (Baha, 2026-12-07):** `ZORLUK: basit` geliştirici kartı Nemotron yüksek eforla çalışır: kartın DOSYALAR listesine yama yazar, motor uygular, Gemini kontrol eder; yama tutmazsa ya da Nemotron çökerse iş kendiliğinden GPT Sol orta'ya geçer. Nemotron 504/limit verirse 20 dk çağrılmaz.
4. **Kontrolcü.** CEO onaylı dalgayı `motor.mjs dalga --plan <dosya>` ile başlatır. İşçiler çalışır, KABUL koşar, hata aynı işin sahibine döner (en çok iki düzeltme). Dalga bitince CEO bir özet alır, kararı verir ve düzeltme yollar. İş veya kontrol başına bildirim kurulmaz.
5. **Bağlam.** Önce başlıklar, sonra yalnız gereken bölüm. Sürekli yüklenen çekirdek kısa tutulur. Örnekler, şablonlar, görseller, listeler ve oyun kitapları birebir referanslara taşınabilir. Bu karar 2026-12-03'ün kısaltma ve taşıma yasağını günceller. `agents/_ortak.md` içindeki `## Map` kalır. Proje `CLAUDE.md`/`AGENTS.md` de kısa çekirdek + harita olur: kurallar depoda konu dosyalarında (bulut ve Codex görebilsin), durum ve roadmap kasada (Baha, 2026-12-07; örnek Zihinsel Güç).
6. **Araç ve skill.** Ajanın işine göre dar araç listesi kullan, `ToolSearch` açık kalır. Her ajan önce tek zorunlu skill'i açar. Diğerlerini gerektiğinde haritadan seçer. Talimatlar neden, örnek ve başlangıç noktası verir, yöntem seçimi ajanda kalır.
7. **Hafıza.** Kod için `graphify query` ve `graphify-out/GRAPH_REPORT.md` başlıklarını kullan. Karar ve ders için Avenox Obsidian kasasında `beyin.py context` ve not başlıklarından ilerle. Kota dersleri `knowledge/concepts/claude-hak-dersleri.md` dosyasında yer alır. Gerektiğinde ara.

8. **Claude hakkını koru.** Ana oturum Opus kalır (plan ve karar), otomatik sıkıştırma 500k kalır. Bir dalganın bütün işlerini tek arka plan komutu bekler; iş başına bildirim ve ara durum mesajı yok. Opus ajanı ikinci kez açılmaz; küçük takip işi Sonnet, Haiku ya da GPT'ye gider. Mekanik döngü (render, yükleme, toplu betik) çok adımlı Claude işine dönüşmez.
9. **Önce proje merkez notu (Baha, 2026-12-08).** Obsidian kasasında `🏰 300-Projects/<Proje>/<Proje>.md` tek giriş noktasıdır (oturum kancası bağlantı listesini verir); oradan yalnız gereken durum/karar notunu ya da kod modülü notunu aç. Notlar proje değişince kendiliğinden tazelenir (Ajan Ofisi kancası `hooks/tazele.mjs`). **Sonra graphify ve Obsidian.** Ana oturum da ajanlar da kodu graphify'dan, karar ve dersi kasadan bulur; başlığa bakar, gerekirse tümünü okur, gerekmiyorsa okumaz.
10. **Gemini hakkı bitince** işler Nemotron (basit toplama/özet) ve Terra (geri kalan) arasında paylaştırılır.
11. **Gözlem.** Her ajan işinden sonra CEO kasadaki `knowledge/concepts/ajan-gozlem.md` defterine bir satır yazar (motor · rol · efor, iş, sonuç, not). Sayılar `node araclar/gozlem.mjs` (ajan-ofisi-kaynak). Baha isteyince ikisinden "hangi ajan nerede verimli" raporu çıkar (2026-12-07).
12. **Okuma her modelde aynı.** Claude, GPT/Codex (`~/.codex/AGENTS.md`), Gemini (`~/.gemini/GEMINI.md`) ve motor emri: önce harita, sonra yalnız gereken dosya/başlık; kod graphify'dan (2026-12-07).

## Güvenlik ve yetki
- **App Store/Google Play incelemesine gönderme ya da yayınlama yalnızca ben açıkça "gönder" deyince yapılır.**
- Anahtarlar (`AuthKey_*.p8`, `.env`, imza dosyaları) asla depoya girmez.
- Bir projenin anahtarını, hesabını ya da sertifikasını başka bir projede ilk kez kullanmadan önce sor.
- Kalıcı silme yapma. Benim hesaplarıma girip paylaşım yapma; sosyal medya, web ve ödeme işlemlerini ben yaparım.

GPT'nin 5 saatlik ve haftalık sınırı ayrı ayrı yüzde 75 (2026-12-06'dan beri geçici olarak %98, `gpt.json`). Sınıra gelince motor durur, sonraki motoru Baha seçer. Ayrıntı için haritadan yalnız gereken başlığı aç.

## Başlık haritası

- `~/.claude/kurallar/calisma.md` · çalışma tarzı, iletişim ve teslim.
- `~/.claude/kurallar/ofis.md` · kaynak depo, Plan Kartı, motor ve efor, denetim, GPT sınırı, devir.
- `~/.claude/kurallar/hafiza.md` · skill listesi, graphify ve Avenox kasası.
- `~/.claude/kurallar/urun-ve-video.md` · ürün stratejisi, görev alanları, görsel zevk ve izlet kuyruğu.
- `~/.claude/kurallar/kod-ve-yayin.md` · git, build, mağaza gönderimi ve gizlilik beyanı.
- `~/.claude/kurallar/guvenlik-ve-hesaplar.md` · sırlar, hesap izinleri, vergi ve ilk ödeme.
- `~/.claude/kurallar/hatirlatmalar.md` · bağlantı, oturum ve video izlet kontrolleri.
- `~/.claude/kurallar/onceki-ofis-kararlari.md` · model, hak ve bağlam kararlarının tarihçesi.
