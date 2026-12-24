# Hücre Çekirdeklerinden Görüntü Sekansını Belirleme

**YZM507 Sayısal Görüntü İşleme · Final Projesi (2026–2027 Güz)** · Halil Çankaroğlu

Bir çekirdeğin, bir de karedeki bütün çekirdeklerin hangi mikroskop sekansından (01 veya 02) geldiği tahmin edilir.
Aynı kareler iki segmentasyon yöntemiyle işlenir ve sonuçlar karşılaştırılır:

- **A:** [ara sınav projesinde](https://github.com/halilcankaroglu/yzm507-cell-counting) kilitlenen klasik yöntem (Pipeline D)
- **B:** sıfırdan eğitilen U-Net

## Sonuçlar (test)
| Ölçü | A | B |
|---|---|---|
| Dice (ST referansı) | 0,894 | 0,962 |
| Sayım MAE (TRA) | 3,59 | 0,97 |
| D07, çekirdek, dengeli doğruluk | 0,679 | 0,601 |
| D15, çekirdek, dengeli doğruluk | 0,663 | 0,558 |
| D12, kare, dengeli doğruluk | 1,000 | 0,971 |
| D16, kare, dengeli doğruluk | 0,765 | 0,794 |

Test ve geliştirme karelerinde aynı çekirdek izleri bulunduğundan bu sonuçlar yeni kayıtlara genellenemez.

## Test kaydı
| Commit | İçerik |
|---|---|
| `9ccacb6` | Yapılandırma ve test tahminleri (ölçütler hesaplanmadan önce) |
| `32e2431` | Test ölçütleri ve kontrol deneyleri |
| `41e6194` | Bonus B2 ve B4, güncel süreler |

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
1. `UNet_Starter.ipynb`: GPU seçin, `PILOT = False` ile tümünü çalıştırın. `best_model.pth` ve eğitim kaydı oluşur.
2. `main.ipynb`: GPU seçin (U-Net tahmini için) ve hücreleri sırayla çalıştırın. Test ölçütleri yalnızca `TEST_ACIK = True` iken ve depodaki tahminler yenileriyle aynıysa hesaplanır.

Model ağırlığı (`best_model.pth`) depoda değildir, özel teslimdedir. Bildirilen çalışma Google Colab'da CUDA GPU ile yapılmıştır.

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
| `visual_guess.csv`, `control_visual.csv` | Sayısal sonuçlardan önce kaydedilen görsel tahminler ve D12 ile karşılaştırma |
| `training.csv` | U-Net eğitim kaydı |
| `postprocess_grid.csv` | Doğrulamada denenen son işlem ayarları |
| `segmentation.csv`, `segmentation_summary.csv` | Kare bazında ve özet segmentasyon, sayım, süre |
| `glcm_experiment.csv` | GLCM düzey ve uzaklık deneyi |
| `cells.csv`, `frames.csv` | Çekirdek ve kare öznitelikleri |
| `selection.csv`, `models.json` | Öznitelik sıralaması, seçim ve model değerleri |
| `predictions.csv`, `metrics.csv` | D01–D16 tahminleri ve ölçütleri |
| `d15_comparison.csv` | D06, D07 ve D15 karşılaştırması |
| `control_preprocessing.csv`, `control_preprocessing_effect.csv` | Ön işleme deneyi |
| `control_boundary.csv`, `errors.csv` | Sınır hatası ve hata listesi |
| `bonus_b2.csv`, `bonus_b2_agreement.csv` | Bonus B2: ortak çekirdeklerde A ve B |
| `bonus_b4.csv`, `bonus_b4_matching.csv` | Bonus B4: geliştirmede görülmemiş izler |
| `figures/` | Ham görüntü içermeyen grafikler |

CSV ve JSON dosyaları `main.ipynb` çalıştırıldığında oluşur.

## Yapay zekâ kullanımı
Yönergenin yorumlanmasında, kod taslaklarının hazırlanmasında, sonuçların denetlenmesinde ve rapor taslağında Claude (Anthropic) kullanılmıştır.
