# Ödev 5: IEEE 754 Single-Precision (32-bit) Bit Ayrıştırıcı ve Sınıf Belirleyici

Bu çalışma, **Bilgisayar Organizasyonu ve Mimarisi** dersi kapsamında 32-bitlik tek duyarlıklı (single-precision) kayan noktalı sayıların IEEE 754 standardına göre bit alanlarına ayrıştırılmasını ve sayı sınıflarının belirlenmesini içerir.

---

## 📌 Bit Alanları
| Bit Aralığı | Alan | Genişlik | Açıklama |
| :---: | :---: | :---: | :---: |
| `[31]` | `isaret` | 1 bit | İşaret biti (`0`: Pozitif, `1`: Negatif) |
| `[30:23]` | `us` | 8 bit | Yanlı (biased) üs değeri |
| `[22:0]` | `kesir` | 23 bit | Kesir (mantissa / significand) alanı |

---

## 📊 Sınıflandırma Kuralları
| Üs (`us`) | Kesir (`kesir`) | Sınıf | Çıkış Bayrağı |
| :---: | :---: | :---: | :---: |
| `8'h00` | `0` | Sıfır (±0) | `sifir = 1` |
| `8'h00` | `≠ 0` | Denormal (Subnormal) | `denormal = 1` |
| `8'h01 – 8'hFE` | Herhangi | Normal | `normal = 1` |
| `8'hFF` | `0` | Sonsuz (±Inf) | `sonsuz = 1` |
| `8'hFF` | `≠ 0` | NaN (Not a Number) | `nan = 1` |

---

## 🛠️ Simülasyon Ortamı
* **Platform:** [EDA Playground](https://edaplayground.com/)
* **Dil:** SystemVerilog
* **Görüntüleyici:** EPWave
* **Test Sayısı:** 13 köşe durum vektörü (`+0`, `-0`, normal, denormal sınırları, `±Inf`, quiet/signaling `NaN`)