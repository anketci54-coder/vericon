# HANDOFF (en fazla yarım sayfa)

Güncelleme: 2026-11-29
Son bilinen SHA: `git log -1` (bu dosyayı içeren commit)

## Şu an tek açık iş
**7.6 destek e-postası:** `support@vericon.site` arayüzde görünür olacak (kod görevi). Başlamadı.
- Adres kullanıcıdan alındı; posta kutusunun gerçekten e-posta alıp almadığı BLOKE (kullanıcı teyit eder).
- İlk pilot 7 gün, elle kapatma (`financial_access_enabled=false`); admin paneli ve ödeme kapsam dışı.

## BİTTİ
- **7.1 temizliği** (2026-11-29, `6bcb085`, origin=VPS): `tenant-isolation-check.js` repodan ve canlıdan silindi, nginx location kaldırıldı. Canlı conf deploy conf ile `cmp` aynı, `nginx -t` ok, reload yapıldı. `/tenant-isolation-check.js` 404; `/`, `/finance-audit.js`, `/app.bundle.js` 200. Yedekler `/root/backup-web/*.20261129-194647`.
- **7.2 kabulü** (2026-11-29): test tenant C ile `docs/pilot-onboarding.md` baştan sona uygulandı; C son durum `ownership_verified=true`, `financial_access_enabled=false`. AGENTS §6c kapandı. Ayrıntı `docs/history.md`.
- **7.1 sonrası arayüz düzeltmesi** `8587756`.
- A=`hudys3-p0`, B=`vericon-tenant-b-test`: ikisi `financial_access_enabled=true` (AGENTS 6b; geri alma: bayrak `false`).
- graphify skill kurulu, `graphify-out/` `.gitignore`'da, `private/.env` kaynağı grafta yok; AGENTS/CLAUDE.md değişmedi. Kalsın/kaldırılsın kararı IDEAS'te.

## BİTMEDİ
- Bayrak `false` dalı (bundle metni) canlıda ölçülmedi; 7.3'te. `/favicon.ico` 404.
- IDEAS: docnumber bölümünde `REVIEW_CURRENCY_OR_TOTAL_UNKNOWN` belge varken başlık "No receipts matched yet" diyor.
- Adım 6 kabul ölçütleri yazılmadı. M4 bilerek ölçülmedi.

## BLOKE
- `support@vericon.site` posta kutusu alıyor mu: kullanıcı teyidi.
- Gerçek müşteri QBO: Intuit üretim anahtarları (7.7). Receipt ödeme alanı beyaz listesi yok.
- 7.4 token iptali ve müşteri bağlantı kesme yolu (AGENTS §6 ayrı onay); `app.bundle.js` kaynağı repoda yok.
- Eski CLI `invalid_grant` doğrulanmadı. Dış kapılar: 2.5, 2.6–2.7, 2.8, 4.3.

## Yapılmayacaklar
- Eski CLI OAuth kurtarma, OAuth URL üretme; yeni test yığını, refactor, yeni doküman; Profit/Intelligence

Fikir kutusu: `IDEAS.md`. Eski içerik: `docs/history.md`.
