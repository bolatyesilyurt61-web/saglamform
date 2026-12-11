# SağlamForm

Kamera ile egzersiz formunu gerçek zamanlı analiz eden, Türkçe sesli koçluk veren web uygulaması (TÜBİTAK 2204-A projesi).

## Klasör yapısı
- `index.html` — uygulamanın kendisi
- `mp/` — MediaPipe Pose model dosyaları (internet olmadan da çalışması için)
- `voice/emmi.js` — Koç Atalay'ın ses paketi
- `voice/andrea.js` — Koç Elif'in ses paketi
- `.nojekyll` — GitHub Pages'in dosyaları olduğu gibi sunması için

## GitHub Pages'e yükleme
1. Depoda **Add file → Upload files**'a tıkla.
2. Bu klasörün **içindekileri** (index.html, mp, voice, README.md, .nojekyll) sürükleyip bırak; aynı adlı eski dosyaların yerine geçer.
3. **Commit changes**'e bas. Bir iki dakika sonra site güncellenir.

Kamera ve mikrofon yalnızca https üzerinden (GitHub Pages) ya da bilgisayarda yerel olarak açıldığında çalışır.
