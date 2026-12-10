# (+90)DarkMaster English

Birleşik, GitHub Pages üzerinde yayınlanmaya hazır statik İngilizce öğrenme sitesi. Geliştirici: **Metehan Sağırlı**.

## İçerik

- `index.html` — ortak ana sayfa ve araç seçimi
- `verbs.html` — aranabilir İngilizce düzensiz fiil sözlüğü (V1, V2, V3, Türkçe anlam ve telaffuz)
- `sentences.html` — cümle dönüştürücü
- `quiz.html` — 10/20/30 soruluk, karışık/V2/V3/Türkçe modlu quiz, puan ve yanlış cevap özeti
- `styles.css`, `navigation.js` — ortak duyarlı gezinme ve ana sayfa stilleri

Sayfalar mevcut kaynakların içerik ve etkileşimlerini koruyacak şekilde ayrı HTML dosyaları olarak tutulur; üst menüyle aynı sitenin parçaları gibi gezinilir. Google Fonts ve fiil sözlüğündeki Tailwind CDN bağlantıları nedeniyle ilgili özgün görünüm için internet bağlantısı gerekir. Temel sayfa içeriği ve quiz/cümle işlevleri tarayıcıda çalışır.

## GitHub Pages ile yayınlama

1. GitHub'da yeni, boş bir repository oluştur. Örnek ad: `darkmaster-english`.
2. Bu klasördeki **dosya ve klasörleri** repository'nin köküne yükle. `index.html` kökte bulunmalı; `darkmaster-english` klasörünü bir alt klasör olarak yükleme.
3. GitHub repository'sinde **Settings → Pages** sayfasını aç.
4. **Build and deployment** altında **Deploy from a branch** seç.
5. Branch olarak `main`, klasör olarak `/(root)` seçip **Save**'e tıkla.
6. Pages adresi oluşana kadar aynı ayar ekranını yenile. Proje sitesi adresi genellikle `https://KULLANICI_ADI.github.io/REPOSITORY_ADI/` biçimindedir.

`index.html`, `verbs.html`, `sentences.html` ve `quiz.html` aynı kökte kaldığı için menü bağlantıları ek yapılandırma gerektirmez. Güncelleme yapmak için yeni dosyaları aynı repository köküne yükleyip commit et.

## Yerelde açma

`index.html` dosyasını tarayıcıda aç. Sözlük araması, cümle dönüştürücü ve quiz tarayıcıda etkileşimlidir.
