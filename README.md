# Hücre Çekirdeklerinden Görüntü Sekansını Belirleme

**YZM507 Sayısal Görüntü İşleme · Final Projesi (2026–2027 Güz)** · Halil Çankaroğlu

Bir çekirdeğin, bir de karedeki bütün çekirdeklerin hangi mikroskop sekansından (01 veya 02) geldiği tahmin edilir.
Aynı kareler iki segmentasyon yöntemiyle işlenir ve sonuçlar karşılaştırılır:

- **A:** [ara sınav projesinde](https://github.com/halilcankaroglu/yzm507-cell-counting) kilitlenen klasik yöntem (Pipeline D)
- **B:** sıfırdan eğitilen U-Net

> **Durum:** Aşama 1 (veri bölünmesi, envanter, kontroller). Sonuçlar tamamlandıkça eklenecektir.

## Veri seti
- Cell Tracking Challenge, [Fluo-N2DH-GOWT1](https://celltrackingchallenge.net/2d-datasets/), yalnızca [eğitim arşivi](https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip)
- Defterler arşivi otomatik indirir. **Ham görüntüler ve maskeler bu depoda yoktur.**

## Veri bölünmesi
| Grup | Kareler (her iki sekans) | Toplam |
|---|---|---|
| Test | 000–016 | 34 |
| Doğrulama | 022–037 | 32 |
| Geliştirme | 043–091 | 98 |
| Tampon (kullanılmaz) | 017–021, 038–042 | 20 |

Seed: 29016 + 2026 = **31042**.

Final testindeki 7 kare ara sınav projesinde de kullanılmıştır: 01/t004, 01/t012 ve 02/t000–t004.

## Çalıştırma (Google Colab)
1. `main.ipynb`: hücreleri sırayla çalıştırın. GPU gerekmez. Drive kullanmak istemiyorsanız `USE_DRIVE = False` yapın.
2. `UNet_Starter.ipynb`: GPU seçin. Önce `PILOT = True` ile deneyin, ardından `PILOT = False` yapıp oturumu yeniden başlatın ve tümünü çalıştırın.

Yerelde: `pip install -r requirements.txt` (dosyayı `main.ipynb` kullanılan sürümlerle üretir). Veri konumu `CTC_DATA_DIR`, çıktı klasörü `YZM_OUT` ortam değişkeniyle değiştirilebilir.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `main.ipynb` | Analiz defteri |
| `UNet_Starter.ipynb` | Dersin öğretim elemanının sağladığı U-Net eğitim defteri (öğrenci numarası girilmiş hâli) |
| `config.json`, `split.csv` | Ortak ayarlar ve veri bölünmesi |
| `inventory.csv` | Kare bazında boyut, tip ve yoğunluk aralığı |
| `gt_coverage.csv` | GT/SEG maskelerinin TRA işaretlerine göre kapsamı |
| `track_overlap.csv` | Bloklar arasında tekrarlanan çekirdek izleri |
| `visual_guess.csv` | Sayısal sonuçlardan önce kaydedilen görsel tahminler |

CSV ve JSON dosyaları `main.ipynb` çalıştırıldığında oluşur.

## Yapay zekâ kullanımı
Yönergenin yorumlanması ve kod taslaklarının hazırlanmasında Claude (Anthropic) yardımcı olarak kullanılmıştır.
