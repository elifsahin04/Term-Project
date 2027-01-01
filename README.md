# PPG ile nabız tahmini, sinyal kalitesi ve AF tarama

Bitirme projesi. Bilekten alınan PPG sinyalinden nabız tahmin edilir, güvenilmez bölümler bir kalite modeliyle (Quality Gate) elenir ve ayrı bir veri setinde AF (atriyal fibrilasyon) taraması denenir.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `PPG_gorevler.ipynb` | Görev 1-3: tüm kayıtlarda test, kalite etiketi, kalite kapısı |
| `PPG_gorevler_4_5_6.ipynb` | Görev 4-6: kalite modeli, AF tarama, rapor grafikleri |
| `ciktilar/` | Üretilen tablolar (`.csv`, `.npz`) ve grafikler (`.png`) |

## Sonuçlar

Modeller, eğitimde hiç yer almayan kişilerde test edildi.

| | PPG-Sport | PPG-DaLiA |
|---|---|---|
| Kişi / 8 sn'lik pencere | 30 / 78.000 | 15 / 64.697 |
| HR MAE, kapıdan önce | 15,3 BPM | 9,7 BPM |
| HR MAE, kapıdan sonra (yalnızca PPG) | 4,2 BPM | 3,6 BPM |
| Kapıdan geçen pencere | %31 | %50 |
| Kalite modeli AUC (Random Forest) | 0,902 | 0,875 |

**AF tarama (MIMIC PERform AF, 35 kişi, kişi düzeyi, Random Forest):** doğruluk 0,943, F1 0,950, AUC 0,961 (%95 güven aralığı 0,87-1,00).

![Quality Gate öncesi ve sonrası, PPG-Sport](ciktilar/gorev6_once_sonra_ppg_sport.png)

## Sınırlılıklar

- Ortalama sonucu dinlenme kayıtları iyileştiriyor. Basketbolda kapıdan sonra hata 9,1 BPM ve pencerelerin yalnızca %6,5'i kalıyor.
- AF verisi yalnızca 35 yoğun bakım hastasından geliyor. Sonuç ön niteliktedir, spor sırasındaki kullanıma genellenemez ve tanı amacı taşımaz.
- `gorev4_kalite_modeli.csv` içindeki "yalnızca hareketli" satırı, PPG-DaLiA için "oturma hariç" anlamına gelir.

## Çalıştırma

Gerekenler: Python 3, Jupyter ve `numpy pandas scipy matplotlib scikit-learn` (Anaconda ile birlikte gelir).

1. Aşağıdaki veri setlerini indirip notebook'larla aynı klasöre ayıklayın.
2. Önce `PPG_gorevler.ipynb`, sonra `PPG_gorevler_4_5_6.ipynb` dosyasını baştan sona çalıştırın.

## Veri setleri

Veriler bu depoda yer almaz, kaynaklarından indirilmelidir. Kullanım koşulları için kaynak sayfalarına bakın.

- **PPG-Sport:** https://github.com/LaserHu/PPG-Sport (makale: https://dl.acm.org/doi/10.1145/3810216)
- **PPG-DaLiA:** Reiss, A., Indlekofer, I., Schmidt, P. (2019). UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/495/ppg+dalia
- **MIMIC PERform AF:** https://zenodo.org/records/6807403 (`mimic_perform_af_csv.zip` ve `mimic_perform_non_af_csv.zip`)
