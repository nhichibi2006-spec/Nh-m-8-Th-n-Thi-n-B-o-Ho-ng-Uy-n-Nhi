# Nghiên cứu Tình huống Giáo dục (Case Study): Ước lượng Khoảng tin cậy và Phân tầng Nguy cơ Tử vong ở Bệnh nhân Nhồi máu Cơ tim

* **Mã học liệu:** CS-BIOSTAT-08
* **Lĩnh vực:** Thống kê Y sinh, Khoa học Dữ liệu Y tế, Dịch tễ học Lâm sàng
* **Đối tượng người học:** Sinh viên đại học các ngành Kỹ thuật Y sinh, Khoa học Dữ liệu, Y khoa, Toán ứng dụng & Thống kê.
* **Mục tiêu học tập:**
  1. Hiểu rõ bản chất của ước lượng điểm và sự cần thiết của khoảng tin cậy (Confidence Interval – CI) trong phân tích dữ liệu y tế.
  2. So sánh được ưu, nhược điểm của 3 phương pháp ước lượng 95% CI cho tỷ lệ nhị thức: **Wald**, **Wilson Score** và **Clopper-Pearson**.
  3. Thực hành kiểm định giả thuyết $\chi^2$ và tính toán Tỷ suất chênh (Odds Ratio – OR) để phân tầng nguy cơ lâm sàng.
  4. Nhận diện được sai lệch chọn mẫu (selection bias) và biến gây nhiễu (confounding variable) trong diễn giải kết quả y sinh.

---

## 1. Bối cảnh Bài toán (Problem Context)

Nhồi máu cơ tim (Myocardial Infarction – MI) là một tình trạng cấp cứu tim mạch tối khẩn cấp, xảy ra khi dòng máu nuôi cơ tim bị tắc nghẽn đột ngột dẫn đến hoại tử tế bào cơ tim. Trong thực hành lâm sàng và quản lý y tế, việc xác định chính xác tỷ lệ tử vong nội viện và nhận diện các nhóm bệnh nhân có nguy cơ cao là cơ sở để phân bổ nguồn lực hồi sức tích cực.

Giả sử bạn là một chuyên viên phân tích dữ liệu y sinh được giao nhiệm vụ khảo sát hồ sơ bệnh án của **1.700 bệnh nhân** nhập viện vì nhồi máu cơ tim tại Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20 (Nga) trong giai đoạn 1992–1995 (*Myocardial Infarction Complications Database*). 

Ban lãnh đạo khoa Tim mạch đặt ra cho bạn 3 yêu cầu cốt lõi:
1. Ước lượng tỷ lệ tử vong nội viện chung và cung cấp biên độ dao động đáng tin cậy (khoảng tin cậy 95%) cho tỷ lệ này.
2. So sánh các phương pháp tính khoảng tin cậy khác nhau để chọn ra công cụ chuẩn xác nhất, đặc biệt khi khảo sát các biến chứng hiếm gặp hoặc các nhóm bệnh nhân có cỡ mẫu nhỏ.
3. Phân tầng nguy cơ tử vong dựa trên 5 đặc điểm lâm sàng nền tảng: **Tuổi tác, Giới tính, Tiền sử Tăng huyết áp, Đái tháo đường** và **Tiền sử Nhồi máu cơ tim cũ**.

---

## 2. Bộ dữ liệu Mẫu Ẩn danh (Anonymized Sample Dataset)

Tập dữ liệu gốc gồm $N = 1.700$ bản ghi đã được loại bỏ thông tin định danh cá nhân (chỉ giữ lại mã `ID` ngẫu nhiên) và trích xuất 7 biến cốt lõi:

* `ID`: Mã định danh ẩn danh của bệnh án.
* `AGE_GROUP`: Nhóm tuổi (`< 50`, `50 - 65`, `> 65`).
* `SEX`: Giới tính (`0` = Nữ, `1` = Nam).
* `HTN`: Tiền sử tăng huyết áp (`0` = Không, `1` = Có).
* `DM`: Tiền sử đái tháo đường (`0` = Không, `1` = Có).
* `PREV_MI`: Tiền sử nhồi máu cơ tim (`0` = Lần đầu, `1` = Tái phát).
* `LET_IS`: Kết cục lâm sàng gốc (`0` = Sống sót; `1` = Sốc tim; `2` = Phù phổi cấp; `3` = Vỡ tim; `4` = Tiến triển suy tim; `5` = Thuyên tắc huyết khối; `6` = Vô tâm thu; `7` = Rung thất).
* `DEATH_ALL`: Biến kết cục nhị phân hóa (`0` = Sống sót khi `LET_IS = 0`; `1` = Tử vong do mọi nguyên nhân khi `LET_IS` $\in \{1..7\}$).

### Bảng trích xuất 10 bản ghi mẫu đầu tiên (đã ẩn danh)

| ID | AGE_GROUP | SEX | HTN | DM | PREV_MI | LET_IS | DEATH_ALL |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `PT_0001` | `> 65` | 1 | 1 | 0 | 1 | 0 | 0 |
| `PT_0002` | `50 - 65` | 1 | 0 | 0 | 1 | 0 | 0 |
| `PT_0003` | `50 - 65` | 1 | 1 | 0 | 0 | 0 | 0 |
| `PT_0004` | `> 65` | 0 | 1 | 0 | 0 | 1 | 1 |
| `PT_0005` | `50 - 65` | 1 | 1 | 0 | 0 | 0 | 0 |
| `PT_0006` | `50 - 65` | 1 | 0 | 0 | 0 | 0 | 0 |
| `PT_0007` | `> 65` | 1 | 1 | 0 | 1 | 3 | 1 |
| `PT_0008` | `50 - 65` | 1 | 1 | 0 | 0 | 0 | 0 |
| `PT_0009` | `< 50` | 1 | 1 | 0 | 0 | 0 | 0 |
| `PT_0010` | `> 65` | 0 | 1 | 1 | 1 | 0 | 0 |

*(Ghi chú: Trong toàn bộ 1.700 bản ghi thực tế, tỷ lệ dữ liệu khuyết ở các biến nền rất thấp ($< 1\%$): tuổi khuyết 8 ca, tiền sử NMCT khuyết 4 ca, tăng huyết áp khuyết 9 ca, đái tháo đường khuyết 11 ca).*

---

## 3. Câu hỏi Thảo luận & Bài tập Thực hành (Discussion Questions)

### Phần A: Tư duy Thống kê & Phương pháp luận
1. **Xử lý dữ liệu khuyết:** Tại sao trong bài toán này ta nên chọn phương pháp *phân tích theo trường hợp khả dụng (Available-case analysis)* thay vì xóa bỏ toàn bộ các dòng có ô trống (Complete-case analysis) hoặc điền giá trị trung bình/mode?
2. **So sánh khoảng tin cậy:** Khi khảo sát nhóm bệnh nhân trẻ (`< 50` tuổi, $n = 221$, số ca tử vong $k = 7$), khoảng tin cậy 95% của phương pháp **Wald** cho cận dưới là $0,86\%$, trong khi **Wilson Score** là $1,54\%$ và **Clopper-Pearson** là $1,28\%$. Hãy giải thích tại sao phương pháp Wald lại thất bại trong tình huống này?

### Phần B: Phân tích Lâm sàng & Dịch tễ học
3. **Nghịch lý giới tính và Biến gây nhiễu (Confounding):** Kết quả phân tích đơn biến cho thấy nữ giới có tỷ lệ tử vong là $21,57\%$ so với $12,58\%$ ở nam giới ($\text{OR} = 1,91; p < 0,001$). Tuy nhiên, dữ liệu mô tả cho thấy tuổi trung bình của nữ trong mẫu là $67,6$ tuổi, còn nam là $58,4$ tuổi ($57,5\%$ nữ trên 65 tuổi so với chỉ $23,8\%$ ở nam). Bạn có thể kết luận *"Giới tính nữ là yếu tố nguy cơ độc lập gây tử vong do nhồi máu cơ tim"* hay không? Đề xuất phương pháp thống kê để giải quyết vấn đề này.
4. **Hiệu chỉnh đa kiểm định (Multiple Testing):** Khi kiểm định đồng thời 5 yếu tố nguy cơ ở mức ý nghĩa $\alpha = 0,05$, yếu tố Tăng huyết áp cho giá trị $p = 0,011$. Nếu áp dụng hiệu chỉnh Bonferroni ($\alpha_{\text{new}} = 0,05 / 5 = 0,01$), kết luận về mối liên quan của tăng huyết áp sẽ thay đổi như thế nào?
5. **Tính khái quát hóa (Generalizability):** Liệu có thể dùng con số tỷ lệ tử vong $15,94\%$ ($95\% \text{ CI}: 14,28\% - 17,76\%$) từ nghiên cứu này để dự báo tỷ lệ tử vong cho bệnh nhân nhồi máu cơ tim tại Việt Nam năm 2026 không? Tại sao?

---

## 4. Hướng dẫn Giải bằng Mã nguồn (Python Solution Guide)

Dưới đây là mã nguồn Python chuẩn mực sử dụng thư viện `numpy`, `scipy` và `statsmodels` giúp sinh viên tái lập toàn bộ kết quả nghiên cứu từ dữ liệu tổng hợp.

```python
import numpy as np
import pandas as pd
from scipy import stats
import statsmodels.stats.proportion as smp

# ==============================================================================
# 1. TÍNH TOÁN & SO SÁNH 3 PHƯƠNG PHÁP KHOẢNG TIN CẬY 95% (95% CI)
# ==============================================================================
def compare_binomial_ci(k, n, alpha=0.05):
    """
    Tính tỷ lệ điểm và 3 khoảng tin cậy 95% (Wald, Wilson, Clopper-Pearson)
    """
    p_hat = k / n
    
    # (a) Wald (Normal approximation)
    wald_low, wald_high = smp.proportion_confint(k, n, alpha=alpha, method='normal')
    wald_low = max(0.0, wald_low) # Ràng buộc không âm
    
    # (b) Wilson Score
    wilson_low, wilson_high = smp.proportion_confint(k, n, alpha=alpha, method='wilson')
    
    # (c) Clopper-Pearson (Exact binomial)
    cp_low, cp_high = smp.proportion_confint(k, n, alpha=alpha, method='beta')
    
    results = pd.DataFrame({
        'Phương pháp': ['Wald', 'Wilson Score', 'Clopper-Pearson'],
        'Cận dưới (%)': [wald_low*100, wilson_low*100, cp_low*100],
        'Cận trên (%)': [wald_high*100, wilson_high*100, cp_high*100],
        'Độ rộng (điểm %)': [(wald_high-wald_low)*100, 
                             (wilson_high-wilson_low)*100, 
                             (cp_high-cp_low)*100]
    })
    print(f"--- Tỷ lệ điểm p_hat = {p_hat*100:.2f}% (k={k}, n={n}) ---")
    return results.round(3)

# Chạy cho tỷ lệ tử vong chung (k = 271, n = 1700)
print(compare_binomial_ci(k=271, n=1700))
print("\n")

# Chạy cho nhóm nhỏ: Tuổi < 50 (k = 7, n = 221) để thấy sự sai lệch của Wald
print(compare_binomial_ci(k=7, n=221))
print("\n")

# ==============================================================================
# 2. KIỂM ĐỊNH CHI-BÌNH PHƯƠNG (CHI-SQUARE) & TỶ SUẤT CHÊNH (ODDS RATIO - OR)
# ==============================================================================
def analyze_risk_factor_2x2(factor_name, a, b, c, d):
    """
    Tính kiểm định Chi-square và Odds Ratio (95% CI Woolf) cho bảng 2x2:
    - Nhóm phơi nhiễm (Có yếu tố nguy cơ): a = Tử vong, b = Sống sót
    - Nhóm tham chiếu (Không có yếu tố nguy cơ): c = Tử vong, d = Sống sót
    """
    table = np.array([[a, b], [c, d]])
    
    # Kiểm định Chi-square (không hiệu chỉnh liên tục Yates để khớp công thức chuẩn)
    chi2, p_val, dof, _ = stats.chi2_contingency(table, correction=False)
    
    # Tính Odds Ratio và 95% CI theo phương pháp Woolf
    odds_ratio = (a * d) / (b * c)
    se_log_or = np.sqrt(1/a + 1/b + 1/c + 1/d)
    z = stats.norm.ppf(0.975)
    
    ci_low = np.exp(np.log(odds_ratio) - z * se_log_or)
    ci_high = np.exp(np.log(odds_ratio) + z * se_log_or)
    
    print(f"=== Yếu tố: {factor_name} ===")
    print(f"Tỷ lệ tử vong nhóm nguy cơ : {a/(a+b)*100:.2f}% ({a}/{a+b})")
    print(f"Tỷ lệ tử vong nhóm tham chiếu: {c/(c+d)*100:.2f}% ({c}/{c+d})")
    print(f"Chi-square = {chi2:.2f}, df = {dof}, p-value = {p_val:.4f}")
    print(f"Odds Ratio (OR) = {odds_ratio:.2f} (95% CI: {ci_low:.2f} - {ci_high:.2f})\n")

# Kiểm chứng với các yếu tố lâm sàng từ báo cáo:
# 1. Giới tính (Nữ vs Nam)
analyze_risk_factor_2x2("Giới tính (Nữ vs Nam)", a=137, b=498, c=134, d=931)

# 2. Đái tháo đường (Có vs Không)
analyze_risk_factor_2x2("Đái tháo đường (Có vs Không)", a=55, b=173, c=209, d=1252)

# 3. Tiền sử NMCT (Tái phát vs Lần đầu)
analyze_risk_factor_2x2("Tiền sử NMCT (Tái phát vs Lần đầu)", a=132, b=504, c=136, d=924)

# 4. Tăng huyết áp (Có vs Không)
analyze_risk_factor_2x2("Tăng huyết áp (Có vs Không)", a=187, b=899, c=76, d=529)
```

---

## 5. Gợi ý Đáp án Thảo luận cho Giảng viên (Instructor Notes)

* **Câu 1:** Tỷ lệ dữ liệu khuyết rất thấp ($<1\%$) và phân bố rải rác. *Available-case analysis* giúp bảo toàn cỡ mẫu tối đa cho từng bảng tần số riêng biệt mà không làm méo phân phối tự nhiên như các phương pháp điền khuyết (imputation).
* **Câu 2:** Phân phối nhị thức với $p$ rất nhỏ ($3,17\%$) bị lệch phải (right-skewed) mạnh. Công thức Wald ép khoảng tin cậy đối xứng quanh $\hat{p}$ dựa trên xấp xỉ chuẩn, khiến cận dưới bị kéo tụt xuống sát $0$. Ngược lại, **Wilson Score** tự động dịch chuyển tâm khoảng tin cậy về phía $0,5$, giữ được độ bao phủ sát mức danh nghĩa $95\%$.
* **Câu 3:** **Không thể kết luận.** Tuổi tác chính là một **biến gây nhiễu (confounder)** điển hình vì tuổi vừa liên quan mạnh đến giới tính trong mẫu này (nữ già hơn nam gần 10 tuổi), vừa là yếu tố tiên lượng tử vong mạnh nhất ($\text{OR} = 9,61$). Cần dùng **Hồi quy Logistic đa biến (Multivariable Logistic Regression)** để tính $\text{OR}$ hiệu chỉnh (Adjusted OR).
* **Câu 4:** Với $p = 0,011 > 0,01$, mối liên quan của tăng huyết áp không còn đạt ý nghĩa thống kê sau hiệu chỉnh Bonferroni, cho thấy đây chỉ là một tín hiệu gợi ý thay vì bằng chứng vững chắc.
* **Câu 5:** **Không thể áp dụng trực tiếp.** Dữ liệu thu thập tại một bệnh viện ở Nga giai đoạn 1992–1995, trước khi kỹ thuật can thiệp mạch vành qua da (PCI), đặt stent và thuốc tiêu sợi huyết thế hệ mới được phổ biến. Tỷ lệ tử vong thực tế hiện nay thấp hơn đáng kể nhờ tiến bộ y học.