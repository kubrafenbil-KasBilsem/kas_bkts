# Bayi Stok Sayım — BKTS Karşılaştırma

Tarayıcı üzerinden çalışan, kurulum gerektirmeyen stok sayım ve BKTS karşılaştırma uygulaması (`index.html`). Fiziki sayım (kamera/GS1 DataMatrix veya manuel giriş) ile BKTS stok listesini karşılaştırır; sonuçları **karekod (`raw`) bilgisi dahil** ekranda gösterir ve **Excel (`.xlsx`)** veya **CSV** olarak indirir.

## Özellikler

- **Kamera ile Okuma:** `BarcodeDetector` (öncelikli) ve ZXing fallback desteği ile DataMatrix, QR, Code 128 ve EAN-13 okuma.
- **GS1 / Seri No Ayrıştırma:** GS1 AI `01` (GTIN), `10` (Lot), `17` (SKT) ve `21` (Seri No) ayrıştırma; ayrıca *Pozisyon*, *Regex* veya *Tamamı* modları.
- **Tekrar Sayım Koruması:** Aynı seri numarası tekrar okutulduğunda uyarı verir ve mükerrer kayıt eklemez.
- **BKTS İçe Aktarma:** `.xlsx`, `.xls`, `.csv`, `.tsv`, `.txt` dosyaları veya doğrudan yapıştırma ile yükleme; otomatik kolon eşleştirme (**Ürün, GTIN, Lot, SKT, Miktar, Seri No, Karekod**).
- **Karekodlu Raporlama:** Seri bazlı veya toplam/miktar bazlı karşılaştırma; **Kayıp**, **Fazla**, **Fark** ve **Eşleşen** kırılımları.
- **Excel & Yedek Dışa Aktarma:** Çok sekmeli `bkts_rapor.xlsx` (*Özet, Tümü, Kayıp, Fazla, Fark, Eşleşen*), `bkts_rapor.csv`, `fiziki_sayim.csv` ve `bkts_yedek.json`.

## Kurulum ve GitHub Pages'te Yayınlama

1. Depoda **`index.html`** dosyasını oluşturun veya güncelleyin.
2. Bu kılavuzu **`README.md`** adıyla depoya ekleyin.
3. GitHub Pages aktifse değişiklik sonrası sayfayı sert yenileyin (`Ctrl+F5` / `Cmd+Shift+R` veya gizli sekme).
4. Kamera erişimi için sayfanın **HTTPS** üzerinde (`github.io` veya `localhost`) açılması gerekir.

## Kullanım Adımları

### 1. Fiziki Sekmesi (Sayım)
1. **Kamerayı Başlat** ile arka kamerayı açın ve kutudaki karekodu okutun.
2. Gerekirse **Manuel Giriş** alanından seri no/GS1, GTIN, ürün adı, lot ve SKT ekleyin.
3. **Seri No Ayarları** bölümünden kaynağa uygun modu seçin ve **Önizleme** ile ayrıştırmayı kontrol edin.
4. BKTS yüklüyse **GTIN Eşleştir** ile eksik ürün adlarını otomatik doldurun.
5. **Örnek Veri** butonu ile akışı hızlıca test edebilirsiniz.

### 2. BKTS Sekmesi (Sistem Stoğu)
1. **Dosya Seç** ile Excel (`.xlsx`/`.xls`) veya CSV/TSV dosyanızı yükleyin (veya **CSV / TSV Yapıştır** alanını kullanın).
2. **Kolon Eşleştirme** tablosunda alanların doğru sütunlara bağlı olduğunu kontrol edip **Uygula** deyin.
3. Önizleme tablosunda **Birim** (seri bazlı) veya **Toplam** (miktar bazlı) modunun algılandığını doğrulayın.

### 3. Rapor Sekmesi (Karşılaştırma ve İndirme)
1. **Karşılaştır** butonuna basın.
2. KPI kartlarını, ürün özetlerini ve **Karekod** sütununu içeren tabloları inceleyin.
3. **Excel (.xlsx)** ile çok sekmeli raporu indirin; SheetJS CDN'ine erişilemezse uygulama uyarı verip **CSV** indirmeye geçer.

### 4. Alt Bar (Yedekleme)
- **JSON / JSON Yükle:** Fiziki sayım, BKTS listesi ve ayarları tek dosyada yedekleyin veya geri yükleyin.
- **Fiziki CSV:** Sayım listesini dışa aktarın.

## Notlar ve Sorun Giderme

- **Veri Saklama:** Kayıtlar tarayıcı `localStorage` alanında tutulur; cihaz/tarayıcı değiştirmeden önce JSON yedeği alın.
- **Excel Okuma/Yazma:** SheetJS kütüphanesi ilk Excel işleminde CDN üzerinden yüklenir; ağ kısıtı varsa CSV/TSV yapıştırma yöntemini kullanın.
- **Kamera Açılmıyor:** Tarayıcı kamera iznini kontrol edin ve başka bir sekmenin kamerayı meşgul etmediğinden emin olun.
