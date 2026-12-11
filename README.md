# saltmere.github.io
Saltmere — Ders değil, dizi. İngilizce polisiye uygulamasının tanıtım sitesi.

- Bağımlılık yok: `index.html`, `styles.css`, `app.js`. Yazı tipleri `fonts/` altında (SIL OFL, Latin + Türkçe alt küme).
- Görseller ve klipler uygulamanın kendi sahnelerinden (`img/`, `medya/`), sesler uygulamadaki karakter seslerinden (`ses/`).
- Mağaza bağlantıları doğrudan `index.html` içinde (`a.store`); link önizlemeleri ve arama botları da görür.
- Gizlilik politikası `/gizlilik/`, kullanım koşulları `/kosullar/`, destek `/destek/` (kaynak: ana depodaki `yayin/gizlilik.html`, `yayin/KULLANIM_KOSULLARI.md` → `tools/yayin/kosullar.py`, `yayin/destek.html`).
- Hareketi azalt açıkken bütün döngüler ve 3D eğilme kapalıdır; içerik JS olmadan da tam görünür.
