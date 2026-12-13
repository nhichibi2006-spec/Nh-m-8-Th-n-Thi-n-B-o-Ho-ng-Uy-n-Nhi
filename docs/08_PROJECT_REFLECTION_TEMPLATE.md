**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 08. Tổng kết và bài học

## Phản tư

* **Khó khăn và cách vượt qua (ví dụ cụ thể):**

  1. **Xử lý cấu trúc biến phức tạp và giá trị khuyết trong bộ dữ liệu lâm sàng** $124$ **cột:** Rút trích $7$ biến cốt lõi sang sheet làm sạch độc lập, dùng hàm `IF` lồng nhau gắn nhãn `"Khuyết"` cho các bản ghi thiếu ($8$ ca tuổi, $9$ ca THA, $4$ ca tiền sử NMCT) và dùng PivotTable lọc cục bộ để kiểm soát chính xác tuyệt đối mẫu số $n$.

  2. **Sai sót số liệu phân tầng tuổi ở phiên bản nháp đầu tiên (Tuần 10) và cách khắc phục:** Do viết nhầm điều kiện ngưỡng tuổi, bản nháp đầu tính nhầm cỡ mẫu nhóm $< 50$ tuổi là $259$ ca và $50 - 65$ tuổi là $814$ ca. Qua kiểm tra chéo độc lập giữa hai thành viên bằng PivotTable và `COUNTIFS`, nhóm đã phát hiện và chuẩn hóa lại thành $221$ ca (`< 50 tuổi`) và $852$ ca (`50 – 65 tuổi`), cập nhật đồng bộ sang toàn bộ biểu đồ, slide và báo cáo Word.

  3. **Hiện tượng lệch biên của khoảng tin cậy Wald ở các phân nhóm tử vong hiếm:** Khi tính $95\%\text{ CI}$ cho thuyên tắc huyết khối ($k = 12/1.700$) và nhóm $< 50$ tuổi ($k = 7/221$), Wald cho cận dưới bị kéo tụt quá thấp ($0,31\%$ và $0,86\%$). Nhóm đã đối chiếu với Brown, Cai & DasGupta (2001) và triển khai thêm Wilson Score cùng Clopper-Pearson (`BETA.INV` trên Excel) để chứng minh tính ưu việt của Wilson Score.

* **Quyết định sẽ làm khác (và lý do):**

  1. **Phân tầng chéo đa chiều (*Stratified Analysis*) và hiệu chỉnh nhiễu ngay từ đầu:** Thiết kế ngay bảng phân tầng chéo $\text{Giới tính} \times \text{Nhóm tuổi}$ và tính Mantel-Haenszel Odds Ratio ($\text{OR}_{\text{MH}}$) trên Excel để kiểm soát triệt để biến gây nhiễu tuổi tác giữa nữ ($67,6$ tuổi) và nam ($58,4$ tuổi).

  2. **Tự động hóa kiểm tra chéo công thức ngay từ bước thiết kế bảng tính:** Thiết lập cột kiểm tra tổng (*Check Sum*) tự động đối chiếu tổng cỡ mẫu từng phân tầng với $N = 1.700$ trừ đi số ca `"Khuyết"` để phát hiện tức thì sai lệch công thức.

* **Hướng phát triển (dữ liệu, phân tích, ứng dụng):**

  1. **Về dữ liệu:** Mở rộng khai thác các biến cận lâm sàng (phân suất tống máu, độ Killip, men tim) và đối chiếu với các bộ dữ liệu tim mạch hiện đại có can thiệp PCI.

  2. **Về phương pháp phân tích:** Nâng cấp sang mô hình hồi quy logistic đa biến trên R hoặc Python để ước lượng tỷ suất chênh hiệu chỉnh (*Adjusted OR*), đánh giá AUC-ROC và độ hiệu chuẩn (*Calibration*).

  3. **Về ứng dụng thực tiễn:** Xây dựng bảng điểm phân tầng nguy cơ nhanh (*Risk Scoring Card*) hỗ trợ nhận diện sớm bệnh nhân nhồi máu cơ tim nguy cơ cao (tuổi $> 65$, đái tháo đường, NMCT tái phát) cần ưu tiên hồi sức huyết động.

## Tiêu chí đạt

* \[x\] **Nêu ít nhất một sai lầm thật và cách sửa:** Đã trình bày cụ thể sai sót trong công thức phân tầng ngưỡng tuổi ở bản nháp Tuần 10 khiến số liệu bị lệch $259/814$, quá trình phát hiện qua kiểm thử chéo và cách chuẩn hóa lại chính xác thành $221/852$ trên toàn bộ báo cáo.

## Lỗi thường gặp

* **Viết chung chung:** *(Đã tránh: mọi bài học rút ra đều gắn liền với con số, tên biến, hàm Excel cụ thể \[`IF`, `PivotTable`, `BETA.INV`\] và kết quả thực nghiệm của chính dự án nhóm).*