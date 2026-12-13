# 🫀 Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

[![License: CC BY 4.0](https://img.shields.io/badge/Data_License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Tool: Microsoft Excel](https://img.shields.io/badge/Analysis-Microsoft_Excel-217346.svg)](#)
[![Course: Biomedical Data Statistics](https://img.shields.io/badge/HUST-SEEE_Biomedical_Statistics-b31b1b.svg)](#)

> **Đồ án học phần:** Phương pháp thống kê dữ liệu y sinh  
> **Đơn vị:** Trường Điện – Điện tử (SEEE), Đại học Bách khoa Hà Nội (HUST)  
> **Nhóm thực hiện (Nhóm 8):** Hoàng Đỗ Uyển Nhi (`202414558`) – Thân Thiên Bảo (`202414474`)  
> **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy  

---

## 📌 Tổng quan dự án

Trong dịch tễ học lâm sàng, việc chỉ báo cáo một tỷ lệ tử vong điểm duy nhất ($\hat{p} = k/n$) không thể hiện được sai số ngẫu nhiên do chọn mẫu, đặc biệt khi phân tầng theo các nhóm nguy cơ có cỡ mẫu nhỏ hoặc biến cố hiếm gặp.

Dự án này khai thác bộ dữ liệu công khai **Myocardial Infarction Complications Database** ($N = 1.700$ bệnh án nội viện thu thập tại Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20, Nga, giai đoạn 1992–1995) nhằm:
1. **Ước lượng điểm và đối chiếu 3 phương pháp khoảng tin cậy 95% (95% CI):** So sánh trực diện hiệu năng giữa **Wald** (xấp xỉ chuẩn), **Wilson Score** (chuẩn mực chính thức) và **Clopper-Pearson** (chính xác nhị thức) cho tỷ lệ tử vong chung và 7 nguyên nhân tử vong chuyên biệt (`LET_IS`).
2. **Phân tầng nguy cơ lâm sàng & Kiểm định giả thuyết:** Đánh giá mối liên quan và mức độ gia tăng tỷ suất chênh tử vong thô ($\text{OR}$ kèm 95% CI Woolf) qua kiểm định Khi bình phương ($\chi^2$) theo 5 đặc điểm nền lúc nhập viện: **Nhóm tuổi**, **Giới tính**, **Tăng huyết áp**, **Đái tháo đường** và **Tiền sử nhồi máu cơ tim cũ**.

---

## 📊 Tóm tắt kết quả chính

* **Tỷ lệ tử vong nội viện chung:** **$15,94\%$** ($271/1.700$ bệnh nhân) — **95% CI Wilson Score: $14,28\% - 17,76\%$** (độ rộng $3,48$ điểm phần trăm).
* **Nguyên nhân tử vong chủ đạo (`LET_IS`):** **Sốc tim** chiếm tỷ trọng cao nhất ($110/271$ ca; **$40,6\%$** số ca tử vong), tiếp theo là **Vỡ tim** ($54/271$ ca; **$19,9\%$**).
* **Phân tầng yếu tố nguy cơ:**
  * **Tuổi $> 65$** là yếu tố liên quan mạnh nhất ($\chi^2 = 59,45;\; p < 0,001$; **$\text{OR} = 9,61$**, 95% CI: $4,42 - 20,85$ so với nhóm $< 50$ tuổi).
  * **Đái tháo đường** ($\text{OR} = 1,90;\; p < 0,001$) và **Nhồi máu cơ tim tái phát** ($\text{OR} = 1,78;\; p < 0,001$) đều làm tăng tỷ suất chênh tử vong gần gấp đôi và giữ vững ý nghĩa thống kê sau hiệu chỉnh đa kiểm định **Bonferroni** ($\alpha = 0,01$).
  * **Giới tính nữ** có tỷ suất chênh thô $\text{OR} = 1,91$ ($p < 0,001$), nhưng chịu tác động gây nhiễu mạnh từ cấu trúc tuổi (tuổi trung bình nữ là $67,6$ so với $58,4$ ở nam).
  * **Tăng huyết áp** ($\text{OR} = 1,45;\; p = 0,011$) chỉ mang tính gợi ý thống kê sau hiệu chỉnh Bonferroni.

---

## 🗂️ Cấu trúc kho lưu trữ

```text
├── data/
│   ├── Dataset Myocardial infarction complications.xlsx   # Dữ liệu gốc (1.700 bệnh nhân, 124 biến) & các sheet phân tích
│   └── data_dictionary.csv                                # Từ điển ánh xạ tên biến, mã hóa và đơn vị đo lường
├── docs/
│   ├── 01_CLINICAL_QUESTION_TEMPLATE.md                   # Câu hỏi lâm sàng (PECO) và giả thuyết thống kê
│   ├── 02_DATA_AUDIT_TEMPLATE.md                          # Kiểm toán dữ liệu, đánh giá FAIR và nhật ký làm sạch
│   ├── 03_LITERATURE_REVIEW_TEMPLATE.md                   # Tổng quan y văn và ma trận bằng chứng
│   ├── 04_REPRODUCIBILITY_PLAN_TEMPLATE.md                # Kế hoạch tái lập quy trình trên Excel
│   ├── 05_STATISTICAL_ANALYSIS_PLAN.md                    # Kế hoạch phân tích thống kê (SAP) & kiểm soát đa so sánh
│   ├── 06_MODEL_EVALUATION_TEMPLATE.md                    # Đánh giá kết quả, chẩn đoán giả định và rủi ro lâm sàng
│   ├── 07_ETHICAL_REVIEW_TEMPLATE.md                      # Đánh giá đạo đức nghiên cứu y sinh & ẩn danh dữ liệu
│   └── 08_PROJECT_REFLECTION_TEMPLATE.md                  # Tổng kết, bài học kinh nghiệm và hướng phát triển
├── figures/
│   ├── fig1_workflow.png                                  # Sơ đồ quy trình xử lý và phân tích thống kê
│   ├── fig2_pie_outcome.png                               # Phân bố kết quả điều trị nội viện (LET_IS)
│   ├── fig3_ci_width.png                                  # So sánh độ rộng 95% CI giữa Wald, Wilson và Clopper-Pearson
│   └── fig4_forest_wilson.png                             # Biểu đồ tỷ lệ tử vong và 95% CI Wilson theo phân nhóm
├── reports/
│   ├── final_report.md                                    # Báo cáo tổng kết dạng Markdown
│   └── N08_HoangDoUyenNhi_ThanThienBao_Final_Report_V2_2.docx  # Báo cáo Word hoàn chỉnh
├── slides/
│   └── Phuong_phap_thong_ke_du_lieu_Y_Sinh_Nhom8.pptx     # Slide thuyết trình bảo vệ đề tài
└── README.md
```

---

## 🔄 Hướng dẫn tái lập kết quả (Reproducibility)

Toàn bộ quy trình tính toán được triển khai tất định trên **Microsoft Excel** (Microsoft 365 / Excel 2021 trở lên) mà không cần cài đặt môi trường lập trình:

1. **Dữ liệu gốc (`Raw_Data`):** Giữ nguyên trạng $1.700$ bản ghi và $124$ cột từ tệp nguồn UCI/GigaDB.
2. **Làm sạch & Phân tầng (`Cleaned_Data`):** Trích xuất $7$ biến cốt lõi (`ID`, `AGE`, `SEX`, `INF_ANAM`, `GB`, `endocr_01`, `LET_IS`) và tạo $4$ biến dẫn xuất (`DEATH_ALL`, `AGE_GROUP`, `HTN_GROUP`, `PREV_MI_GROUP`), gắn nhãn `"Khuyết"` cho các ô trống ($< 0,7\%$).
3. **Bảng tần số (`PivotTables`):** Làm mới (`Data -> Refresh All`) để xuất tự động $5$ bảng tần số chéo $O_{ij}$ theo cơ chế *available-case analysis*.
4. **Ước lượng 95% CI (`CI_95_Analysis`):** Tự động tính khoảng tin cậy qua các hàm chuẩn `NORM.S.INV(0.975)` (Wald, Wilson Score) và `BETA.INV` (Clopper-Pearson).
5. **Kiểm định giả thuyết (`Hypothesis_Tests`):** Tính tần số kỳ vọng $E_{ij} = (R_i \times C_j)/N$, kiểm định $\chi^2$ qua `CHISQ.TEST` / `CHISQ.INV.RT` và tính $\text{OR}$ cùng 95% CI Woolf.

---

## 📚 Nguồn dữ liệu & Trích dẫn chính

* **Bộ dữ liệu gốc (CC BY 4.0):** Golovenkin, S. E., et al. (2020). *Myocardial infarction complications* [Dataset]. UCI Machine Learning Repository / University of Leicester. DOI: [`10.25392/leicester.data.12045261.v3`](https://doi.org/10.25392/leicester.data.12045261.v3)
* **Bài báo mô tả dữ liệu:** Golovenkin, S. E., Bac, J., Chervov, A., Mirkes, E. M., Orlova, Y. V., Barillot, E., Gorban, A. N., & Zinovyev, A. (2020). Trajectories, bifurcations, and pseudo-time in large clinical datasets: applications to myocardial infarction and diabetes data. *GigaScience*, 9(11), giaa128. DOI: [`10.1093/gigascience/giaa128`](https://doi.org/10.1093/gigascience/giaa128)
* **Phương pháp luận 95% CI:** Brown, L. D., Cai, T. T., & DasGupta, A. (2001). Interval estimation for a binomial proportion. *Statistical Science*, 16(2), 101–133. DOI: [`10.1214/ss/1009213286`](https://doi.org/10.1214/ss/1009213286)

> **Lưu ý đạo đức & phạm vi sử dụng:** Dữ liệu đã được khử định danh hoàn toàn ở nguồn phát hành. Kết quả nghiên cứu chỉ phục vụ mục đích học thuật và minh họa phương pháp thống kê y sinh trên dữ liệu hồi cứu giai đoạn 1992–1995, không dùng để chẩn đoán hay ra quyết định điều trị lâm sàng trực tiếp.