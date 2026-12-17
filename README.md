# PBSB — Calibrated Pointwise Binomial Sequential Boundaries for Fast Permutation Testing of Machine Learning Models

<p align="center">
  <a href="https://banstie.github.io/pbsb-overview/"><img src="https://img.shields.io/badge/Project%20Page-Live%20Preview-0f766e?style=for-the-badge" alt="Project Page"></a>
  <img src="https://img.shields.io/badge/Status-Manuscript%20in%20Preparation-1e3a5f?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Code-Releasing%20Upon%20Publication-b45309?style=for-the-badge" alt="Code Release">
  <img src="https://img.shields.io/badge/Python-%E2%89%A5%203.9-3776ab?style=for-the-badge" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/License-MIT%20(Planned)-475569?style=for-the-badge" alt="License">
</p>

<p align="center">
  <a href="#english"><b>English</b></a> &nbsp;|&nbsp;
  <a href="#繁體中文"><b>繁體中文</b></a> &nbsp;|&nbsp;
  <a href="https://banstie.github.io/pbsb-overview/"><b>Interactive Project Page (GitHub Pages)</b></a>
</p>

> **Public Overview Notice / 公開展示說明**
> This repository (`Banstie/pbsb-overview`) hosts the **public project overview and GitHub Pages showcase** prior to publication. The complete Python package (`pbsb`), benchmark reproduction scripts, curated experiment tables, and auxiliary formal verification scripts are maintained in a private repository and will be made publicly available at **[`https://github.com/Banstie/pbsb`](https://github.com/Banstie/pbsb)** upon publication.
>
> 本倉庫（`Banstie/pbsb-overview`）為論文發表前之**公開介紹與專案展示頁**。完整 Python 套件（`pbsb`）、實驗重現程式、整理後數據與輔助形式驗證腳本目前保存於私人倉庫，將於論文正式發表後於 **[`https://github.com/Banstie/pbsb`](https://github.com/Banstie/pbsb)** 全面開源。

---

## English

### Why PBSB?

Label-permutation testing is a distribution-free check on whether a machine learning classifier outperforms chance on held-out data (e.g., ROC-AUC). However, conventional exhaustive testing (`Fixed-B` with $B_{\max} = 999$ at $\alpha = 0.05$) requires **1,000 full model refits**, making it costly for neural networks, boosted trees, or multi-model pipelines.

**Pointwise Binomial Sequential Boundaries (PBSB)** monitors the running exceedance count $R_b = \sum_{j=1}^{b} \mathbf{1}(T_j^* \ge T_{\mathrm{obs}})$ after each permutation against two pre-computed binomial quantile boundaries:

* **Early Rejection (Efficacy):** stop and reject $H_0$ once $R_b$ is improbably small under $p = \alpha$.
* **Early Non-Rejection (Futility):** stop and fail to reject $H_0$ once $R_b$ is improbably large under $p = \alpha$.
* **Terminal Agreement:** paths reaching $B_{\max}$ without crossing either boundary are decided by the standard `Fixed-B` rule.

---

### Key Highlights

1. **Exact Finite-Horizon Size Control (Theorem 1):** Under exchangeability, the null size of any PBSB design is bounded by an exact Pólya-urn absorption probability computed via a fast $O(B_{\max}^2)$ forward dynamic program. Ties under exact comparison (as well as any non-negative tolerance $\varepsilon_{\mathrm{tol}} \ge 0$) preserve the upper bound $\le \mathrm{Size}_U(\theta)$.
2. **Monotone 1D Calibration & Subfamily Optimality (Proposition 2 & Corollary 2):** Decisions are monotone in each parameter. Fixing futility parameters $(\gamma_{\mathrm{fut}}, r_{\min})$, a one-dimensional search calibrates $a_{\mathrm{eff}}$ to size $\le \alpha$ and minimizes expected permutations at every true $p$-value within that one-parameter efficacy subfamily.
3. **Validity Under Stratified Train/Test Splits (Proposition 1):** Permuting labels separately within the training and test subsets of a stratified random split preserves exact exchangeability, matching standard ML evaluation workflows.
4. **Substantial Speed-Up Across Benchmarks:** Across **105 simulation settings** (4 model classes) and **4 biomedical datasets** (**10,200 analyses** in Experiment F1), the default `PBSB-balanced` preset:
   * kept mean power loss within **0.007** (**0.005** under independent features),
   * saved **91–97%** of permutations across alternative-hypothesis simulations (and **97.8%** under null Scenario A),
   * achieved **7.4×–21.6×** measured wall-clock speed-up in online execution (Experiment F3),
   * agreed with `Fixed-B` in **≥ 99.8%** of real-data analyses outside the borderline band $[0.01, 0.10)$, and kept **12/12** negative-control combinations within their 95% binomial acceptance band.

---

### Calibrated Presets ($\alpha = 0.05,\ B_{\max} = 999$)

| Preset | $\gamma_{\mathrm{fut}}$ | $r_{\min}$ | Calibrated $a_{\mathrm{eff}}$ | $b_{\min}$ | Exact Pólya Size (Table 2) | $E_{H_0}[\tau]$ | $E_{\text{strong}}[\tau]$ ($p=0.001$) | Recommended Use |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`PBSB-fast`** | 0.10 | 1 | 0.1328 | 40 | 0.05000<sup>†</sup> | **18.2** | **41** | Fast multi-model screening |
| **`PBSB-balanced`** *(default)* | 0.10 | 2 | 0.0994 | 46 | 0.04993 | **23.0** | **47** | Default speed–agreement balance |
| **`PBSB-conservative`** | 0.02 | 1 | 0.0312 | 68 | 0.05000<sup>†</sup> | **44.5** | **71** | High agreement near $\alpha$ |
| *`Fixed-B` (exhaustive baseline)* | — | — | — | — | 0.05000 | 999 | 999 | Exhaustive $p$-value baseline |

<sup>†</sup> Exact Pólya-urn DP sizes are strictly below 0.05 (`0.0499993` for `fast` and `0.0499981` for `conservative`), rounded to `0.05000` at 5 decimal places in Table 2 of the manuscript.

---

### Benchmark Snapshot (Measured Online Wall-Clock Time, Experiment F3)

All sequential procedures were evaluated online on the same permutation sequences (stopping model refits immediately upon crossing a boundary; `Fixed-B` uses $B_{\max}=999$).

| Setting | `Fixed-B` Time | `PBSB-balanced` Speed-Up (Agree) | `PBSB-conservative` Speed-Up (Agree) | Gandy Speed-Up |
| :--- | :---: | :---: | :---: | :---: |
| Breast cancer, MLP ($n=569$) | 143.6 s | **21.2×** (10/10) | **14.2×** (10/10) | 5.6× |
| Breast cancer, MLP ($n_{\mathrm{sub}}=60$) | 58.9 s | **20.9×** (10/10) | **14.5×** (10/10) | 5.7× |
| Breast cancer, LightGBM ($n=569$) | 37.3 s | **21.6×** (10/10) | **14.5×** (10/10) | 5.8× |
| Breast cancer, LightGBM ($n_{\mathrm{sub}}=60$) | 7.1 s | **21.1×** (10/10) | **13.8×** (10/10) | 5.3× |
| ILPD, MLP ($n_{\mathrm{sub}}=80$, near $\alpha$) | 46.2 s | **10.8×** (19/20) | **5.9×** (20/20) | 2.0× |
| ILPD, LightGBM ($n_{\mathrm{sub}}=80$, near $\alpha$) | 6.2 s | **7.4×** (20/20) | **4.9×** (20/20) | 2.1× |

---

### Planned Python API Preview *(Releasing Upon Publication)*

The upcoming `pbsb` package provides a clean `scikit-learn`-compatible interface with automatic calibration for arbitrary $(\alpha, B_{\max})$ and parallel permutation evaluation:

```python
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import RandomForestClassifier
from pbsb import ml_permutation_test

X, y = load_breast_cancer(return_X_y=True)
res = ml_permutation_test(
    RandomForestClassifier(random_state=0),
    X, y,
    scoring="roc_auc",
    design="balanced",
    random_state=0,
)
print(res.summary())
# PBSB-balanced: reject H0 at alpha=0.05 (efficacy stop after 46/999 permutations, R=0, saving 95.4%)
```

> **Scope Note:** PBSB is a **fixed-horizon** sequential decision rule (valid for a pre-specified $B_{\max}$, not anytime-valid) returning a level-$\alpha$ decision (`reject`, `stop_reason`, `n_permutations`, `n_exceedances`) rather than an early-stopped $p$-value.

---

### Code Release Status

* **Target Public Repository:** [`https://github.com/Banstie/pbsb`](https://github.com/Banstie/pbsb) *(currently private prior to publication)*
* **Included Upon Release:** `pbsb` Python package (`scikit-learn` API, exact DP evaluator, auto-calibration, unit tests), full simulation/real-data reproduction scripts, curated CSV summaries, and an optional companion `formal_verification/` folder (auxiliary Lean 4 discrete lemmas + SymPy/exact-rational checks complementing the manuscript proofs).
* **Publication & Citation:** Author details and citation information will be added once the manuscript is published.

---

## 繁體中文

### 研究動機與核心概念

在機器學習分類評估中，標籤置換檢定（label-permutation test）能以無母數方式檢驗模型在測試集上的表現（如 ROC-AUC）是否顯著優於隨機猜測。然而傳統固定預算檢定（`Fixed-B`，$\alpha=0.05,\ B_{\max}=999$）需要**重訓模型 1,000 次**，在類神經網路、梯度提升樹或多模型篩選流程中計算成本極高。

**PBSB（Pointwise Binomial Sequential Boundaries，點狀二項序貫邊界）** 在每次置換後即時追蹤累積超越次數 $R_b = \sum_{j=1}^{b} \mathbf{1}(T_j^* \ge T_{\mathrm{obs}})$，並與事前計算好的兩條二項分位數邊界比較：

* **提早拒絕（Efficacy）：** 當 $R_b$ 低到在 $p=\alpha$ 下幾乎不可能出現時，提早停止並拒絕 $H_0$。
* **提早接受／無效停止（Futility）：** 當 $R_b$ 高到顯然無法達到顯著時，提早停止且不拒絕 $H_0$。
* **終點一致性：** 若走完 $B_{\max}$ 仍未觸及任一早停邊界，則直接採用標準 `Fixed-B` 規則裁決。

---

### 核心亮點

1. **精確有限時域型一誤差控制（Theorem 1）：** 在可交換假設下，任意 PBSB 設計的虛無拒絕率皆受限於 Pólya 甕吸收機率，並可透過 $O(B_{\max}^2)$ 前向動態規劃精確計算；精確比較（以及任意非負容差 $\varepsilon_{\mathrm{tol}}\ge 0$）下的平手皆維持上界 $\le \mathrm{Size}_U(\theta)$。
2. **單調一維校準與子族最優性（Proposition 2 & Corollary 2）：** 決策對各參數單調；固定無效停止參數 $(\gamma_{\mathrm{fut}}, r_{\min})$ 後，僅需一維搜尋即可將效力邊界 $a_{\mathrm{eff}}$ 精準校準至 $\le \alpha$，並在該單參數子族內於每個真實 $p$ 值下最小化期望置換次數。
3. **分層切分內置換之理論有效保證（Proposition 1）：** 在分層隨機切分（stratified train/test split）下，分別於訓練集與測試集內部獨立置換標籤，即可保持精確可交換性，直接適用於標準機器學習評估流程。
4. **大規模模擬與生醫實證大幅加速：** 跨 **105 組模擬設定**（4 類模型）與 **4 個公開生醫資料集**（實驗 F1 共 **10,200 次分析**），預設 `PBSB-balanced`：
   * 平均檢定力損失控制在 **0.007 以內**（獨立特徵情境下僅 **0.005**），
   * 對立假設模擬情境節省 **91–97%** 置換次數（虛無情境 Scenario A 節省 **97.8%**），
   * 線上實際計時加速達 **7.4×–21.6×**（實驗 F3），
   * 在臨界區間 $[0.01, 0.10)$ 以外與 `Fixed-B` 判決一致率達 **≥ 99.8%**，且 **12/12** 組負對照型一誤差全數落在 95% 二項容忍帶內。

---

### 預校準三組推薦參數（$\alpha = 0.05,\ B_{\max} = 999$）

| 預設方案 | $\gamma_{\mathrm{fut}}$ | $r_{\min}$ | 校準後 $a_{\mathrm{eff}}$ | $b_{\min}$ | 精確 Pólya 誤差上界（Table 2） | $H_0$ 期望次數 | 強訊號期望次數 ($p=0.001$) | 適用情境 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`PBSB-fast`** | 0.10 | 1 | 0.1328 | 40 | 0.05000<sup>†</sup> | **18.2** | **41** | 多模型快速初篩 |
| **`PBSB-balanced`**（預設） | 0.10 | 2 | 0.0994 | 46 | 0.04993 | **23.0** | **47** | 速度與一致性最佳平衡 |
| **`PBSB-conservative`** | 0.02 | 1 | 0.0312 | 68 | 0.05000<sup>†</sup> | **44.5** | **71** | 需高度貼近 `Fixed-B` 臨界判決 |
| *`Fixed-B`（傳統基準）* | — | — | — | — | 0.05000 | 999 | 999 | 完整計算經驗 $p$ 值 |

<sup>†</sup> 精確 Pólya 甕動態規劃值嚴格小於 0.05（`fast` 為 `0.0499993`、`conservative` 為 `0.0499981`），於論文 Table 2 四捨五入至小數第 5 位為 `0.05000`。

---

### 開源釋出規劃

* **未來正式開源網址：** [`https://github.com/Banstie/pbsb`](https://github.com/Banstie/pbsb)（論文正式發表前暫維持私人倉庫）
* **發表後將同步釋出：** `pbsb` Python 套件（支援 `scikit-learn` 介面、精確動態規劃評估、自動校準與完整單元測試）、全部論文模擬與生醫實證重現腳本、整理後 CSV 數據表，以及配套倉庫額外附錄 `formal_verification/`（Lean 4 離散輔助引理＋SymPy 有理數核對，補充論文手寫證明）。
* **發表與引用資訊：** 作者資訊與正式引用格式將於論文正式發表後補上。
