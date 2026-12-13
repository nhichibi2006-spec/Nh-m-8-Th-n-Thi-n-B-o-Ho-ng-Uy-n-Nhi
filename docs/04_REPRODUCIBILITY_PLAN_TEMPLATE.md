**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 04. Kế hoạch tái lập

## Quản lý

* **Quy ước nhánh và commit:** Tuân thủ cấu trúc chuẩn của kho lưu trữ theo `CONTRIBUTING.md`: nhánh chính `main` lưu trữ các phiên bản đã chốt số liệu; các cập nhật tài liệu, bảng dữ liệu và báo cáo được thực hiện trên nhánh làm việc riêng trước khi gộp vào `main`. Thông điệp commit phân loại rõ: `data:`, `analysis:`, `docs:`.

* **Môi trường:** Phần mềm bảng tính Microsoft Excel (Microsoft 365 / Excel 2021 trở lên, hỗ trợ đầy đủ các hàm thống kê `NORM.S.INV`, `BETA.INV`, `CHISQ.TEST`, `CHISQ.INV.RT` và công cụ PivotTable). Môi trường Python: Không áp dụng — toàn bộ quá trình làm sạch, phân tầng, tính toán khoảng tin cậy $95\%$ và kiểm định giả thuyết được triển khai trực tiếp bằng hệ thống công thức động trên Excel để đảm bảo bất kỳ thành viên nào (kể cả không lập trình) cũng có thể kiểm tra từng ô công thức và chạy lại ngay lập tức.

* **Từ điển dữ liệu:** Lưu trữ tại `data/data_dictionary.csv` (và đối chiếu đồng bộ với Bảng 1 trong báo cáo Word). Người cập nhật & kiểm chứng: Hoàng Đỗ Uyển Nhi & Thân Thiên Bảo, đối chiếu trực tiếp với tài liệu mô tả biến gốc của Golovenkin et al. (2020).

## Thực thi

* **Trình tự chạy (theo thứ tự các sheet trong tệp Excel phân tích):**

  1. **Bước 1 – Dữ liệu gốc (`Raw_Data`):** Nạp nguyên trạng tệp dữ liệu gốc `Dataset Myocardial infarction complications.xlsx` ($N = 1.700$ hàng, $124$ cột), giữ nguyên không chỉnh sửa trực tiếp.

  2. **Bước 2 – Làm sạch & tạo biến phân tầng (`Cleaned_Data`):** Trích xuất $7$ biến cốt lõi và chạy tự động $4$ cột công thức phân nhóm (`DEATH_ALL`, `AGE_GROUP`, `HTN_GROUP`, `PREV_MI_GROUP`).

  3. **Bước 3 – Tổng hợp bảng tần số (`PivotTables`):** Xuất $5$ bảng tần số chéo $O_{ij}$ (`Count of ID` theo `DEATH_ALL` và từng biến phân tầng), lọc bỏ nhãn `"Khuyết"` / `(blank)` cục bộ.

  4. **Bước 4 – Ước lượng điểm và 3 khoảng tin cậy** $95\%\text{ CI}$ **(`CI_95_Analysis`):** Hệ thống công thức tự động tính tỷ lệ mẫu $\hat{p} = k/n$, cận dưới/cận trên của Wald, Wilson Score và Clopper-Pearson (qua `NORM.S.INV(0.975)` và `BETA.INV`), cùng độ rộng khoảng tin cậy.

  5. **Bước 5 – Kiểm định giả thuyết & Tỷ suất chênh (`Hypothesis_Tests`):** Tính bảng tần số kỳ vọng $E_{ij} = (R_i \times C_j)/N$, xuất $p$-value qua `=CHISQ.TEST(...)`, truy xuất $\chi^2$ qua `=CHISQ.INV.RT(...)`, và tính $\text{OR}$ cùng khoảng tin cậy $95\%$ Woolf.

  6. **Bước 6 – Trực quan hóa (`Charts`):** Cập nhật tự động biểu đồ cột kèm thanh sai số tùy chỉnh (*Custom Error Bars* theo Wilson Score) và biểu đồ cột nhóm so sánh độ rộng $3$ khoảng tin cậy.

* **Hạt giống ngẫu nhiên:** Không áp dụng — toàn bộ quy trình phân tích sử dụng các phép tính tất định (*deterministic*) trên toàn bộ $1.700$ bản ghi.

* **Kết quả chạy lại trên máy sạch (ai chạy, ngày, kết quả, khác biệt):** Hoàng Đỗ Uyển Nhi thực hiện tính toán ban đầu; Thân Thiên Bảo tải độc lập tệp dữ liệu gốc và chạy lại toàn bộ công thức trên máy tính cá nhân Windows khác (Tháng 11/2026). Khi làm mới (*Refresh All*) toàn bộ PivotTable và kiểm tra lại công thức trên máy thứ hai, mọi giá trị đều trùng khớp $100\%$ với bảng kết quả chuẩn ($271/1.700$ ca tử vong chung $= 15,94\%$; $95\%\text{ CI}$ Wilson $14,28\% - 17,76\%$). Đã phát hiện và khắc phục triệt để lỗi nhập nhầm số liệu nhóm tuổi ở phiên bản nháp ban đầu ($259$ và $814$ được chuẩn hóa lại đúng theo PivotTable thành $221$ và $852$).

## Tiêu chí đạt

* \[x\] **Một thành viên không viết mã chạy lại được:** Toàn bộ quy trình được thiết kế bằng công thức Excel chuẩn và PivotTable có ghi chú rõ từng bước, bất kỳ thành viên nào mở file `.xlsx` đều có thể kiểm tra công thức và tái lập kết quả mà không cần cài đặt môi trường lập trình.

## Lỗi thường gặp

* **Sửa dữ liệu bằng tay ngoài mã:** *(Đã tránh: sheet `Raw_Data` được giữ nguyên vẹn* $100\%$*; mọi bước biến đổi biến, gắn nhãn `"Khuyết"` và tính toán đều dùng công thức tự động, không gõ đè số liệu thủ công).*

* **Đường dẫn tuyệt đối trên máy cá nhân:** *(Đã tránh: tất cả liên kết dữ liệu giữa các sheet trong workbook Excel đều dùng tham chiếu ô nội bộ tương đối, không trỏ tới ổ đĩa cục bộ `C:\` hay `D:\`).*