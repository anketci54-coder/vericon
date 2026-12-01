# HANDOFF (en fazla yarım sayfa)

Güncelleme: 2026-12-01
Son bilinen SHA: `git log -1` (bu dosyayı içeren commit)

## Şu an tek açık iş
**7.3:** bayrak `false` dalının (bundle metni) canlıda ölçümü + `/favicon.ico` 404 düzeltmesi. Başlamadı.

## BİTTİ
- **7.6 destek e-postası** (kod `e695bef`, dağıtım 2026-12-01, yedek `/root/backup-web/*.20261201-132653`): masaüstü ve 400px mobilde footer'da `support@vericon.site` görünür, mailto doğru. Posta ImprovMX ile kuruldu (Forward Email `.site`'ı ücretsiz kabul etmedi); teslim kullanıcıyla doğrulandı.
- 7.1 temizliği (`6bcb085`) ve 7.2 kabulü (test tenant C, `financial_access_enabled=false`) kapandı. Ayrıntı `docs/history.md`.
- A=`hudys3-p0`, B=`vericon-tenant-b-test`: ikisi `financial_access_enabled=true` (AGENTS 6b; geri alma: bayrak `false`).
- graphify skill kurulu. `graphify-out/` satırı yalnız VPS'te yerel `.gitignore` değişikliği, commit'lenmedi; kalsın/kaldırılsın kararı açık (IDEAS). `d10.txt` takipsiz, kalsın.

## BİTMEDİ
- Bayrak `false` dalı (bundle metni) canlıda ölçülmedi; 7.3'te. `/favicon.ico` 404.
- IDEAS: docnumber bölümünde `REVIEW_CURRENCY_OR_TOTAL_UNKNOWN` belge varken başlık "No receipts matched yet" diyor.
- Adım 6 kabul ölçütleri yazılmadı. M4 bilerek ölçülmedi.

## BLOKE
- Gerçek müşteri QBO: Intuit üretim anahtarları (7.7). Receipt ödeme alanı beyaz listesi yok.
- 7.4 token iptali ve müşteri bağlantı kesme yolu (AGENTS §6 ayrı onay); `app.bundle.js` kaynağı repoda yok.
- Eski CLI `invalid_grant` doğrulanmadı. Dış kapılar: 2.5, 2.6–2.7, 2.8, 4.3.

## Yapılmayacaklar
- Eski CLI OAuth kurtarma, OAuth URL üretme; yeni test yığını, refactor, yeni doküman; Profit/Intelligence

Fikir kutusu: `IDEAS.md`. Eski içerik: `docs/history.md`.
