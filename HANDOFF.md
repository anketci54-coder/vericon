# HANDOFF (en fazla yarım sayfa)

Güncelleme: 2026-12-05
Son bilinen SHA: `git log -1` (bu dosyayı içeren commit)

## RAFTA, nerede kaldık (proje rafa kaldırıldı 2026-12-05)
1. **Durum:** kod main'de `c4beb36`; canlı son dağıtım `d028852` (2026-12-05 11:11 EET). 7.4 (QBO bağlantı kesme düğmesi) kodu main'de ama DAĞITILMADI ve DENENMEDİ; canlıda düğme yok.
2. **Dönünce ilk adım:** `/dagit c4beb36` (yalnız `web/finance-audit.js`, nginx yok), sonra C hesabında deneme (C'nin QBO yetkisi iptal olur, yeniden yetkilendir). A ve B'ye DOKUNMA (AGENTS §8).
3. **Sonra:** Intuit üretim anahtarı başvurusu (Compliance sekmesi; URL'ler: https://app.vericon.site/privacy.html ve /terms.html; host app.vericon.site; disconnect: `/tenant/quickbooks/disconnect`). Avukat onayı (gizlilik/şartlar DRAFT; governing law ve satıcı kimliği eksik). Gerçek müşteri bulma. 4.3 Shopify dağıtım kararı.
4. **Ödeme/pazarlama (kararsız):** İş Bankası KKTC şubesi, TR IBAN, USD/EUR/TRY hesabı var. Ödeme sağlayıcısı SEÇİLMEDİ (Paddle/Polar/Dodo ülke listeleri kontrol edilecek; Lemon Squeezy yeni üye almıyor). KKTC serbest liman vergi iddiaları DOĞRULANMADI; mali müşavire sor: (a) serbest liman bilişim şirketi yurt dışına yazılım aboneliği satışında hangi vergilerden muaf, (b) kâr Türkiye'ye aktarılınca ne vergilenir. İş Bankası çağrı merkezine sor: KKTC şubesine yurt dışından USD SWIFT ödemesi gelir mi, limit/belge var mı.
5. **Maliyet ve riskler:** netcup RS 1000 G12 Nürnberg 14,87 €/ay (sonraki hesap özeti 29.12.2026); vericon.site Natro bitiş 9 Kasım 2027; sunucuda 8787-8789 çalışıyor, kapatılmadı; A ve B `financial_access_enabled=true` (AGENTS 6b), C false. Supabase boşta kalınca duraklar mı: DOĞRULANMADI, dönünce kontrol et.
6. **Küçük işler:** `IDEAS.md` (mobil link span'ı, kullanılmayan Shopify kapsamları, kart tutarsızlığı, graphify kalsın/kalmasın). VPS'te `.gitignore` değişikliği ve `d10.txt` commit dışı.

## BİTTİ
- 7.5 (`d028852`, dağıtım 2026-12-05): privacy/terms yayında, curl 7 yol 200. Metin DRAFT.
- 7.4 kod `c4beb36` main'de (dağıtılmadı, denenmedi: BİTMEDİ).
- 7.6 `e695bef`, 7.1 `6bcb085`, 7.2 (C) kapandı. Ayrıntı `docs/history.md`.

## BİTMEDİ / BLOKE
- 7.4 dağıtım + C denemesi. `/favicon.ico` 404. Adım 6 kabul ölçütleri yazılmadı.
- BLOKE: Intuit üretim anahtarları (7.7); avukat onayı; `app.bundle.js` kaynağı repoda yok; eski CLI `invalid_grant`; dış kapılar 2.5, 2.6–2.8, 4.3.

## Yapılmayacaklar
- Eski CLI OAuth kurtarma, OAuth URL üretme; yeni test yığını, refactor, yeni doküman; Profit/Intelligence
