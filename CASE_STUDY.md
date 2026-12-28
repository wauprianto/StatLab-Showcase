# Case study · Comparing learning outcomes
## Studi kasus · Perbandingan hasil belajar

**Method / Metode:** two-sided Welch independent-samples t-test  
**Source / Sumber:** [StatLab public synthetic demo](https://statlab-smoky-one.vercel.app/?demo=1), checked 28 December 2026.  
**Scope / Cakupan:** educational synthetic example; not real participant data. Hanya contoh sintetis untuk pembelajaran, bukan data responden nyata.

## 1. Research question / Pertanyaan penelitian

Does the mean synthetic exam score differ between Hybrid and Conventional learning groups?  
Apakah terdapat perbedaan rerata nilai ujian sintetis antara metode belajar Hybrid dan Konvensional?

- H₀: μHybrid − μConventional = 0.
- H₁: μHybrid − μConventional ≠ 0.
- Alpha / taraf signifikansi: 0.05.
- Contrast / urutan selisih: Hybrid − Conventional.

## 2. Data and provenance / Data dan asal

The learning outcomes example contains 140 synthetic observations in three groups. The preselected comparison uses two groups (93 observations); the online-independent group is outside this contrast. Values below are public synthetic summary statistics, not individual records.

Contoh hasil belajar memuat 140 observasi sintetis dalam tiga kelompok. Perbandingan ini hanya menggunakan dua kelompok (93 observasi); kelompok Mandiri Online tidak disertakan. Seluruh angka berikut adalah ringkasan sintetis publik, bukan data mentah.

| Group / Kelompok | n | Mean / Rerata | Sample SD / Simpangan baku sampel |
| --- | ---: | ---: | ---: |
| Hybrid | 47 | 75.13829787234043 | 11.20276660689107 |
| Conventional / Konvensional | 46 | 67.21521739130435 | 10.006108520772127 |
| Mandiri Online (outside contrast) | 47 | 66.36382978723407 | 10.660337410679283 |

All scores are measured in points. Values retain precision for reproduction; the interface rounds displayed values.  
Seluruh skor dalam poin. Presisi dipertahankan untuk reproduksi; antarmuka membulatkan angka.

### Method rationale / Alasan pemilihan metode

Welch compares two independent means without assuming equal population variances. Independence and the appropriateness of treating exam scores as quantitative are assumptions, not conclusions from this test. Inspect distributions, influential outliers and study design before inference. Aggregate summaries alone cannot establish independence or normality.

Welch membandingkan dua rerata independen tanpa mewajibkan varians populasi sama. Independensi dan kesesuaian pengukuran kuantitatif adalah asumsi. Periksa distribusi, pencilan berpengaruh, dan desain penelitian. Ringkasan agregat tidak cukup untuk memastikan independensi maupun normalitas.

## 3. Transparent computation / Perhitungan transparan

Let A = Hybrid and B = Conventional. Define Δ = mean(A) − mean(B), vA = sA²/nA and vB = sB²/nB.

Dengan A = Hybrid, B = Konvensional, Δ adalah selisih rerata, dan vA serta vB adalah estimasi kontribusi varians.

```text
SE = sqrt(vA + vB)
t = Δ / SE
df = (vA + vB)^2 / [vA^2/(nA − 1) + vB^2/(nB − 1)]
p = 2 × P(T_df ≥ |t|)
95% CI = Δ ± t_(0.975, df) × SE
s_pooled = sqrt(((nA − 1)sA² + (nB − 1)sB²)/(nA + nB − 2))
d = Δ / s_pooled
```

Cohen's d is reported using pooled sample SD to match the demo's descriptive standardized difference. It does not impose equal variances on the Welch test.  
Cohen d menggunakan SD gabungan sesuai keluaran demo; hal ini tidak berarti uji Welch mengasumsikan varians sama.

## 4. Reproduce independently / Reproduksi independen

This standalone educational example uses SciPy and only the public summaries above. It is not copied from the private StatLab implementation. Install SciPy (`python -m pip install scipy`), then run the block in Python or a notebook.

Contoh edukatif mandiri di bawah menggunakan SciPy dan ringkasan publik di atas, bukan kode sumber StatLab. Jalankan setelah memasang SciPy.

```python
from math import sqrt
from scipy.stats import t as student_t, ttest_ind_from_stats

n_a, mean_a, sd_a = 47, 75.13829787234043, 11.20276660689107
n_b, mean_b, sd_b = 46, 67.21521739130435, 10.006108520772127
delta = mean_a - mean_b
v_a, v_b = sd_a**2 / n_a, sd_b**2 / n_b
se = sqrt(v_a + v_b)
df = (v_a + v_b)**2 / (v_a**2/(n_a - 1) + v_b**2/(n_b - 1))
test = ttest_ind_from_stats(mean_a, sd_a, n_a,
                            mean_b, sd_b, n_b, equal_var=False)
critical = student_t.ppf(0.975, df)
low, high = delta - critical * se, delta + critical * se
pooled = sqrt(((n_a - 1)*sd_a**2 + (n_b - 1)*sd_b**2)
              / (n_a + n_b - 2))
print(f"Difference={delta:.6f}, SE={se:.6f}")
print(f"t={test.statistic:.6f}, df={df:.6f}, p={test.pvalue:.9f}")
print(f"95% CI=[{low:.6f}, {high:.6f}], Cohen d={delta/pooled:.6f}")
```

### Expected output / Hasil yang diharapkan

```text
Difference=7.923080, SE=2.201551
t=3.598864, df=90.254671, p=0.000521628
95% CI=[3.549484, 12.296677], Cohen d=0.745501
```

Independently run with SciPy 1.17.0. Rounding may differ by the last displayed digit. The figures agree with the public demo's Welch output.

Perhitungan independen dijalankan dengan SciPy 1.17.0. Pembulatan dapat berbeda pada digit terakhir. Hasil sesuai keluaran Welch pada demo publik.

## 5. Reproduce in StatLab / Reproduksi di StatLab

1. Open the [public demo](https://statlab-smoky-one.vercel.app/?demo=1) and select **Studi hasil belajar**.
2. Open **Flow** to inspect the stages, then **Analyze → Uji Welch**.
3. Choose **Hybrid vs Konvensional** and **α = 0.05** (displayed as 0,05).
4. Compare the displayed n, mean, SD, t, df, p, 95% interval and d to the independent output. The UI displays p < 0.001 rather than the full decimal.
5. Open **Journal**. Confirm it reports the same comparison, uncertainty and diagnostic warning.

Buka demo publik, pilih Studi hasil belajar, masuk Flow lalu Analyze → Uji Welch, pilih pasangan Hybrid vs Konvensional dengan α = 0,05. Cocokkan hasil dengan perhitungan Python. Buka Journal untuk memeriksa hasil, interval dan catatan asumsi yang sama.

## 6. Interpretation / Interpretasi

The demo gives t ≈ 3.599, df ≈ 90.255, p ≈ 0.000522 and a 95% confidence interval of [3.549, 12.297] points. Reject H₀ at the preselected 5% significance level. In this synthetic dataset, the Hybrid group mean is 7.923 points higher; Cohen's d ≈ 0.746.

Pada taraf signifikansi 5%, H₀ ditolak. Dalam data sintetis ini, rerata kelompok Hybrid lebih tinggi 7,923 poin dibandingkan Konvensional dengan IK 95% [3,549; 12,297] poin. Cohen d sekitar 0,746.

**Limitations / Keterbatasan:** this is a single unadjusted contrast chosen for illustration. Exploring all three possible pairwise contrasts requires consideration of multiple testing. No randomized treatment assignment or real sampling design is established; the result is not causal, generalizable to real students, or proof of model suitability. The comparison does not assess the effect of covariates. The synthetic summaries reproduce this particular Welch calculation but cannot reproduce every raw-data diagnostic.

Ini adalah satu kontras ilustratif tanpa koreksi perbandingan berganda. Jika seluruh pasangan diuji, pertimbangkan koreksi pengujian berganda. Tidak ada bukti desain acak atau sampling nyata; hasil tidak boleh dianggap kausal atau digeneralisasi. Ringkasan dapat mereproduksi Welch ini, tetapi tidak seluruh diagnostik data mentah.

**Reference / Referensi:** [SciPy: ttest_ind_from_stats (independent t-test using summary statistics)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind_from_stats.html).

[Return to showcase / Kembali ke showcase](README.md)
