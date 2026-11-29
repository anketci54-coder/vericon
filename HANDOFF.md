# HANDOFF (en fazla yarım sayfa)

Güncelleme: 2026-11-29
Son bilinen SHA: `git log -1` (bu dosyayı içeren commit)

## Şu an tek açık iş
**ARAYÜZ/TEMİZLİK:** `tenant-isolation-check.js` dosyası + nginx location kaldırma (nginx reload ayrı onay) ve 7.6 destek e-postası (adres kullanıcıdan). Başlamadı.
- İlk pilot 7 gün, elle kapatma (`financial_access_enabled=false`); admin paneli ve ödeme kapsam dışı.

## BİTTİ
- **7.2 kabulü** (2026-11-29): yeni test tenant C ile `docs/pilot-onboarding.md` baştan sona uygulandı. C: user_id `e6652e56-6f97-420f-a56d-951fb5b2229e`, mağaza `vericon-tenant-c-test.myshopify.com` (USD, #1001 $100, #1002 $50), QBO sandbox US realm `9341458781519827`.
  Kanıt: Supabase satırı → Shopify kimlik dosyası (`private/shopify_tenants`, 0600) → sahiplik (metafield `vericon.owner_proof`) `ownership_verified=true` → QBO yetkilendirme → bayrak true → "Run financial audit" çalıştı (2 sipariş, adapter READY) → bayrak `false`. Son durum: C `ownership_verified=true`, `financial_access_enabled=false`.
- **AGENTS §6c** kullanıldı ve kapandı (yalnız C, bayrak false).
- **7.1 sonrası arayüz düzeltmesi** `8587756` (origin=VPS), yedek `/root/backup-web/*.20261126-172544`. Canlı ölçüm: C "already verified" stilli; A tenant ownership düğmesi 409: "This store uses pilot verification and cannot be verified here."; A denetiminde receipts başlığı "No receipts matched yet…".
- A=`hudys3-p0`, B=`vericon-tenant-b-test`: ikisi `financial_access_enabled=true` (AGENTS 6b; geri alma: bayrak `false`).
- 7.1, 7.2-0/0b/a ayrıntısı `docs/history.md`.

## BİTMEDİ
- `tenant-isolation-check.js` dosyası ve nginx location duruyor, A/B realm ID'leri erişilebilir (kaldırmak nginx reload onayı ister); `/favicon.ico` 404.
- Bayrak `false` dalı (bundle metni) canlıda ölçülmedi; 7.3'te.
- Yeni bulgu (IDEAS): docnumber bölümünde `REVIEW_CURRENCY_OR_TOTAL_UNKNOWN` belge varken başlık "No receipts matched yet" diyor (sayım `document_record_found===true`).
- Adım 6 kabul ölçütleri yazılmadı. M4 bilerek ölçülmedi.

## BLOKE
- Gerçek müşteri QBO: Intuit üretim anahtarları (7.7). Receipt ödeme alanı beyaz listesi yok.
- 7.4 token iptali ve müşteri bağlantı kesme yolu (AGENTS §6 ayrı onay); `app.bundle.js` kaynağı repoda yok.
- Eski CLI `invalid_grant` doğrulanmadı. Dış kapılar: 2.5, 2.6–2.7, 2.8, 4.3.

## Yapılmayacaklar
- Eski CLI OAuth kurtarma, OAuth URL üretme; yeni test yığını, refactor, yeni doküman; Profit/Intelligence

Fikir kutusu: `IDEAS.md`. Eski içerik: `docs/history.md`.
