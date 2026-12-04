# HANDOFF (en fazla yarım sayfa)

Güncelleme: 2026-12-04
Son bilinen SHA: `git log -1` (bu dosyayı içeren commit)

## Şu an tek açık iş
Kullanıcı seçecek: 7.5 gizlilik/kullanım şartları metni, 7.4 token iptali, `/favicon.ico` 404. Başlamadı.

## BİTTİ
- **7.3 ölçüm** (kod yok, 2026-12-02): C hesabı (`financial_access_enabled=false`) ile app.vericon.site'da denetim "AUDIT NOT COMPLETED: Access denied" gösterdi, veri gelmedi; oturum kartı "Financial access is off". Kart tutarsızlığı ve metin sadeliği IDEAS'e yazıldı, düzeltilmedi.
- 7.6 destek e-postası (`e695bef`), 7.1 temizliği (`6bcb085`), 7.2 kabulü (C) kapandı. Ayrıntı `docs/history.md`.
- A=`hudys3-p0`, B=`vericon-tenant-b-test`: ikisi `financial_access_enabled=true` (AGENTS 6b; geri alma: bayrak `false`).
- graphify skill kurulu. `.gitignore` yerel değişikliği (`graphify-out/`) ve `d10.txt` commit dışı, kalsın; kalsın/kaldırılsın kararı IDEAS'te.

## BİTMEDİ
- `/favicon.ico` 404.
- IDEAS: oturum kartı çelişkisi, denetim hata metni, docnumber başlığı.
- Adım 6 kabul ölçütleri yazılmadı. M4 bilerek ölçülmedi.

## BLOKE
- Gerçek müşteri QBO: Intuit üretim anahtarları (7.7). Receipt ödeme alanı beyaz listesi yok.
- 7.4 token iptali ve bağlantı kesme yolu (AGENTS §6 ayrı onay); `app.bundle.js` kaynağı repoda yok.
- Eski CLI `invalid_grant` doğrulanmadı. Dış kapılar: 2.5, 2.6–2.8, 4.3.

## Yapılmayacaklar
- Eski CLI OAuth kurtarma, OAuth URL üretme; yeni test yığını, refactor, yeni doküman; Profit/Intelligence

Fikir kutusu: `IDEAS.md`. Eski içerik: `docs/history.md`.
