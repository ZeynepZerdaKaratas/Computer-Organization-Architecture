# Ödev 6: 8-Bit Register ve Program Sayacı (Program Counter)

Bu çalışma, **Bilgisayar Organizasyonu ve Mimarisi** dersi kapsamında temel bir 8-bit saklayıcı (`register_8bit`) ve bu saklayıcıyı kullanarak çalışan bir Program Sayacı (`program_counter`) tasarımının SystemVerilog ile modellenmesini ve simülasyonunu içerir.

---

## 📌 Mimari Yapı
* **8-Bit Register (`register_8bit`):** Pozitif saat kenarında (`posedge clk`) `en = 1` olduğunda `d` girişini kaydeder; `rst = 1` olduğunda asenkron olarak sıfırlanır (`8'd0`).
* **Program Sayacı (`program_counter`):** Çoklayıcı mantığıyla bir sonraki adresi (`pc_next`) belirler:
  * `jump_en = 0` → `pc + 1` (sıradaki komut)
  * `jump_en = 1` → `jump_addr` (atlama / dallanma adresi)

---

## 🛠️ Simülasyon Ortamı
* **Platform:** [EDA Playground](https://edaplayground.com/)
* **Dil:** SystemVerilog
* **Saat Periyodu:** 10 ns (`#5 clk = ~clk`)

---

## 📊 Test Senaryoları
| Zaman Aralığı | Durum | Beklenen Davranış |
| :---: | :---: | :---: |
| `0 - 12 ns` | Reset (`rst=1`) | `pc = 0` |
| `12 - 40 ns` | Normal Sayma (`en=1, jump_en=0`) | Her saat darbesinde `pc` 1 artar |
| `40 - 60 ns` | Duraklatma (`en=0`) | `pc` değerini korur |
| `60 - 70 ns` | Atlama (`en=1, jump_en=1, jump_addr=20`) | `pc = 20` |
| `70 - 90 ns` | Devam (`en=1, jump_en=0`) | `pc` 20'den itibaren artmaya devam eder |

---

## 🖼️ Simülasyon Görselleri

### Dalga Formu (EPWave)
![EPWave Dalga Formu](docs/epwave_waveform.png)

### Konsol Çıktısı
![Konsol Çıktısı](docs/kod_konsol_cikti.png)