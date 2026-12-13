**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 05. Kế hoạch phân tích thống kê (SAP)

## Biến và phương pháp

* **Biến kết cục (tên cột, kiểu, đơn vị):**

  * **Biến kết cục chính (`DEATH_ALL`):** Biến định tính nhị phân dẫn xuất từ cột `LET_IS` ($0 = \text{Sống sót nội viện}$ khi $\text{LET\_IS} = 0$; $1 = \text{Tử vong nội viện do mọi nguyên nhân}$ khi $\text{LET\_IS} \in \{1, 2, \dots, 7\}$), đo lường theo số ca ($k$) và tỷ lệ phần trăm ($\%$).

  * **Biến kết cục chi tiết (`LET_IS`):** Biến định tính danh nghĩa gồm $8$ mức mã hóa ($0 = \text{Sống sót}$; $1 = \text{Sốc tim}$; $2 = \text{Phù phổi cấp}$; $3 = \text{Vỡ tim}$; $4 = \text{Tiến triển suy tim}$; $5 = \text{Thuyên tắc huyết khối}$; $6 = \text{Vô tâm thu}$; $7 = \text{Rung thất}$).

* **Biến giải thích và gây nhiễu (lý do chọn):**

  * **$5$ biến giải thích / phân tầng nguy cơ lâm sàng lúc nhập viện:** Nhóm tuổi (`AGE_GROUP`: $< 50$ tuổi, $50 - 65$ tuổi, $> 65$ tuổi), Giới tính sinh học (`SEX`: Nữ vs Nam), Tiền sử tăng huyết áp (`HTN_GROUP`), Tiền sử đái tháo đường (`endocr_01`), và Tiền sử nhồi máu cơ tim cũ (`PREV_MI_GROUP`).

  * **Biến gây nhiễu tiềm tàng được nhận diện:** Tuổi tác (`AGE`) là yếu tố gây nhiễu mạnh đối với mối liên quan giữa giới tính (`SEX`) và tỷ lệ tử vong, do bệnh nhân nữ trong mẫu có độ tuổi trung bình cao hơn rõ rệt so với nam giới ($67,6$ tuổi so với $58,4$ tuổi; tỷ lệ $> 65$ tuổi ở nữ là $57,5\%$ so với $23,8\%$ ở nam).

* **Phương pháp chính (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy):**

  1. **Ước lượng điểm và khoảng tin cậy $95\%$ ($\alpha = 0,05$, $z_{0,975} \approx 1,96$):** Tính tỷ lệ tử vong mẫu $\hat{p} = k/n$; lựa chọn Wilson Score làm phương pháp chuẩn mực chính thức, đối chiếu trực diện cận dưới, cận trên và độ rộng khoảng với Wald và Clopper-Pearson.

  2. **Kiểm định giả thuyết thống kê:** Sử dụng Kiểm định Khi bình phương về tính độc lập ($\chi^2$) trên các bảng tần số chéo $r \times c$ (ngưỡng $\alpha = 0,05$).

  3. **Lượng hóa cỡ hiệu ứng (*Effect Size*):** Sử dụng Tỷ suất chênh thô (*Odds Ratio* – $\text{OR}$) kèm khoảng tin cậy $95\%$ theo phương pháp Woolf.

* **Giả định và cách kiểm tra (độc lập, phân phối, phương sai, tỷ lệ nguy cơ):**

  1. Mỗi hàng dữ liệu (`ID` từ $1$ đến $1.700$) là một bệnh nhân độc lập;

  2. Kiểm tra điều kiện xấp xỉ chuẩn $n \cdot \hat{p} \ge 10$ và $n(1 - \hat{p}) \ge 10$ của Wald — khi vi phạm ($k < 10$), ưu tiên Wilson Score và Clopper-Pearson;

  3. Kiểm tra tiêu chuẩn Cochran cho $\chi^2$: tất cả các ô kỳ vọng $E_{ij}$ đều đạt $> 35$ (thỏa mãn $100\%$ ô có $E_{ij} \ge 5$).

## Cỡ mẫu và dự phòng

* **Cỡ mẫu và lực kiểm định (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu):** Sử dụng toàn bộ $N = 1.700$ bệnh nhân sẵn có (cỡ mẫu khả dụng từng phân tầng từ $n = 1.689$ đến $1.700$). Với tỷ lệ tử vong dự kiến quanh mức $15\% - 16\%$, sai số chuẩn $\text{SE} \approx 0,89\%$, đảm bảo độ rộng khoảng tin cậy $95\%$ mục tiêu đạt khoảng $\pm 1,75$ điểm phần trăm (tổng độ rộng $\approx 3,5$ điểm phần trăm). Mức ý nghĩa thống kê $\alpha = 0,05$ (hai phía).

* **Phân tích thay thế và độ nhạy (phương án khi vi phạm giả định):**

  1. Thay thế Wald bằng Wilson Score và Clopper-Pearson khi $k < 20$;

  2. Áp dụng *available-case analysis* cho dữ liệu khuyết thấp ($0,24\% - 0,65\%$);

  3. Đánh giá độ nhạy trước yếu tố gây nhiễu tuổi tác giữa hai giới.

* **Đa so sánh (cách kiểm soát):** Kiểm định đồng thời trên $m = 5$ yếu tố nguy cơ lâm sàng; áp dụng hiệu chỉnh Bonferroni ($\alpha_{\text{Bonferroni}} = 0,05 / 5 = 0,01$). Bốn yếu tố (Nhóm tuổi, Giới tính, Đái tháo đường, Tiền sử NMCT) đạt $p < 0,001$ (vững chắc sau hiệu chỉnh Bonferroni), trong khi Tăng huyết áp ($p = 0,011$) được diễn giải thận trọng ở mức gợi ý thống kê.

## Thay đổi so với kế hoạch

* **Thay đổi và lý do (ngày, nội dung, lý do; không sửa đè kế hoạch cũ):**

  1. **Cập nhật 1 – Chuyển đổi bộ dữ liệu phân tích (Tuần 6–7):** Chuyển sang bộ dữ liệu *Myocardial Infarction Complications Database* ($N = 1.700$, Golovenkin et al., 2020) để có cỡ mẫu lớn và đa dạng biến chứng tử vong.

  2. **Cập nhật 2 – Chuẩn hóa quy tắc phân tầng tuổi trong Excel (Tuần 10–11):** Sửa lại điều kiện ngưỡng tuổi bị lệch đếm ở bản nháp đầu ($259$ và $814$) về đúng chuẩn ($< 50$ tuổi: $221$ ca; $50 - 65$ tuổi: $852$ ca; $> 65$ tuổi: $619$ ca) để khớp $100\%$ với PivotTable.

  3. **Cập nhật 3 – Bổ sung thảo luận về nhiễu tuổi tác và hiệu chỉnh Bonferroni (Tuần 12):** Bổ sung phân tích chéo độ tuổi trung bình giữa hai giới và ngưỡng Bonferroni $\alpha = 0,01$.

## Tiêu chí đạt

* \[x\] **Phương pháp khớp thiết kế và kiểu dữ liệu:** Sử dụng khoảng tin cậy tỷ lệ nhị thức Wilson/Clopper-Pearson/Wald cho biến kết cục nhị phân `DEATH_ALL`, kiểm định $\chi^2$ cho bảng tần số biến định tính và $\text{OR}$ Woolf cho phân tầng $2 \times 2$.

* \[x\] **Thay đổi sau M2 được ghi riêng:** Toàn bộ các điều chỉnh về nguồn dữ liệu, chuẩn hóa ngưỡng phân tầng tuổi và hiệu chỉnh Bonferroni đều được ghi nhận minh bạch tại mục *Thay đổi so với kế hoạch*.

## Lỗi thường gặp

* **Chọn kiểm định sau khi xem p-value:** *(Đã tránh: xác định trước bộ* $5$ *yếu tố nguy cơ lâm sàng cốt lõi và cố định kiểm định* $\chi^2$ *cùng chỉ số* $\text{OR}$ *ngay từ bước thiết kế bảng PivotTable trước khi tính* $p$-value*).*

* **Tính lực kiểm định hậu nghiệm từ chính kết quả:** *(Đã tránh: đánh giá cỡ mẫu dựa trên mục tiêu độ chính xác của sai số chuẩn và độ rộng khoảng tin cậy* $95\%$ *dự kiến* $\approx 3,5$ *điểm phần trăm, tuyệt đối không tính post-hoc power từ* $p$-value *quan sát được).*