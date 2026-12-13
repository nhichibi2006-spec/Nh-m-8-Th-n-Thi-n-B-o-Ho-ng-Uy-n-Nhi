**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 06. Đánh giá kết quả và mô hình

## Hiệu năng

* **Chỉ số phù hợp (tỷ lệ ước lượng điểm, độ rộng khoảng tin cậy, thống kê kiểm định và cỡ hiệu ứng):**

  * **Ước lượng điểm và độ chính xác** $95\%\text{ CI}$**:** Tỷ lệ tử vong nội viện mẫu $\hat{p} = 15,94\%$ ($N = 1.700$). Trên toàn mẫu, Wilson Score đạt độ rộng gọn $3,48\%$ ($14,28\% - 17,76\%$), ngang bằng Wald ($3,48\%$) và gọn hơn Clopper-Pearson ($3,54\%$), đồng thời giữ vững tính hợp lệ biên ở các phân nhóm biến cố hiếm ($k < 20$).

  * **Kiểm định mối liên quan (**$\chi^2$**):** Mạnh nhất ở Nhóm tuổi ($\chi^2 = 59,45$; $p < 0,001$), tiếp theo là Giới tính ($\chi^2 = 24,01$), Tiền sử NMCT ($\chi^2 = 18,76$), Đái tháo đường ($\chi^2 = 14,41$) và Tăng huyết áp ($\chi^2 = 6,42$).

  * **Cỡ hiệu ứng (*Effect Size* –** $\text{OR}$**):** Tuổi $> 65$ ($\text{OR} = 9,61$), tuổi $50 - 65$ ($\text{OR} = 4,82$), nữ giới ($\text{OR} = 1,91$), đái tháo đường ($\text{OR} = 1,90$), NMCT tái phát ($\text{OR} = 1,78$) và tăng huyết áp ($\text{OR} = 1,45$).

* **Bất định (khoảng tin cậy** $95\%$ **cho mỗi chỉ số, cách tính):** Mọi tỷ lệ tử vong ($\hat{p}$) và tỷ suất chênh ($\text{OR}$) đều được báo cáo kèm khoảng tin cậy $95\%$ (Wilson Score cho tỷ lệ phân nhóm, đối chiếu với Wald và Clopper-Pearson; phương pháp Woolf cho $\text{OR}$). Ví dụ nhóm $< 50$ tuổi ($n = 221$, $k = 7$) có khoảng Wilson Score trải từ $1,54\%$ đến $6,39\%$; nhóm đái tháo đường ($n = 228$, $k = 55$) trải từ $19,03\%$ đến $30,08\%$.

* **Chẩn đoán giả định (đồ thị, kiểm tra và kết luận):**

  1. Các phân nhóm $k < 10$ vi phạm giả định đối xứng của Wald (khiến cận dưới nhóm $< 50$ tuổi tụt xuống $0,86\%$ so với $1,54\%$ của Wilson Score), khẳng định Wilson Score tối ưu;

  2. Toàn bộ các ô kỳ vọng $E_{ij}$ đều $> 35$, thỏa mãn $100\%$ tiêu chuẩn Cochran cho $\chi^2$;

  3. Trực quan hóa bằng biểu đồ so sánh độ rộng $3$ loại $95\%\text{ CI}$ và biểu đồ thanh sai số Wilson Score.

## Rủi ro

* **Hiệu chuẩn (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do):** Không áp dụng — nghiên cứu tập trung vào ước lượng khoảng tin cậy dịch tễ học và phân tầng nguy cơ bằng thống kê suy diễn cổ điển, không xây dựng mô hình hồi quy dự báo xác suất cá thể hóa hay mô hình học máy phân loại.

* **Hệ quả của sai lầm (âm tính giả, dương tính giả hoặc sai số đo trong bối cảnh lâm sàng):**

  1. Dùng cận dưới Wald cho biến cố hiếm ($0,86\%$ ở nhóm $< 50$ tuổi hay $0,31\%$ ở thuyên tắc huyết khối) có thể khiến lâm sàng đánh giá thấp ngưỡng rủi ro tối thiểu;

  2. Diễn giải máy móc $\text{OR} = 1,91$ ở nữ giới mà bỏ qua nhiễu tuổi tác sẽ dẫn đến nhận định sai lệch;

  3. Không hiệu chỉnh Bonferroni dễ kết luận quá mức vai trò độc lập của tăng huyết áp ($p = 0,011$).

* **Giới hạn (phạm vi không được suy rộng):** Dữ liệu thu thập hồi cứu tại một bệnh viện duy nhất tại Nga giai đoạn 1992–1995 (trước kỷ nguyên can thiệp mạch vành qua da PCI), do đó tỷ lệ tử vong tuyệt đối ($15,94\%$) không được suy rộng trực tiếp cho thực hành tim mạch hiện đại; các chỉ số $\text{OR}$ đơn biến chỉ phản ánh mối liên quan thống kê nội viện, không chứng minh quan hệ nhân quả.

## Tiêu chí đạt

* \[x\] **Mọi chỉ số chính có khoảng tin cậy hoặc nêu lý do không có:** Tất cả tỷ lệ tử vong chung, tỷ lệ $7$ nguyên nhân tử vong và tỷ lệ/$\text{OR}$ của $5$ nhóm yếu tố nguy cơ đều được tính kèm khoảng tin cậy $95\%$ đầy đủ.

## Lỗi thường gặp

* **Chỉ báo p-value:** *(Đã tránh: luôn báo cáo đồng thời ước lượng điểm* $\hat{p}$*, cỡ hiệu ứng* $\text{OR}$ *và khoảng tin cậy* $95\%$ *Wilson / Woolf bên cạnh trị số* $p$-value\*).\*

* **Đánh giá mô hình trên chính dữ liệu khớp mà không nói rõ:** *(Đã tránh: nêu rõ phạm vi nghiên cứu là phân tích thống kê suy diễn mô tả trên toàn bộ tập dữ liệu quan sát hồi cứu* $N = 1.700$\*).\*