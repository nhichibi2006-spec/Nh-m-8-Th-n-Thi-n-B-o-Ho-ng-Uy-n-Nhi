**ĐẠI HỌC BÁCH KHOA HÀ NỘI**  
**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim
* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo
* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

---

# 01. Câu hỏi lâm sàng

## Bối cảnh

* **Bối cảnh:** Nhồi máu cơ tim cấp (Myocardial Infarction – MI) là biến cố tim mạch cấp cứu có tỷ lệ tử vong nội viện cao do các biến chứng nghiêm trọng như sốc tim, vỡ tim và rối loạn nhịp tim. Trong phân tích dữ liệu lâm sàng hồi cứu, việc chỉ báo cáo một tỷ lệ tử vong điểm duy nhất ($\hat{p}$) không thể hiện được sai số ngẫu nhiên do chọn mẫu, đặc biệt khi phân tầng theo các nhóm nguy cơ có cỡ mẫu nhỏ hoặc biến cố hiếm gặp. Đồng thời, các công trình trước đây trên bộ dữ liệu biến chứng nhồi máu cơ tim (Golovenkin et al., 2020) chủ yếu tập trung vào mô hình hóa hình học không giám sát mà chưa lượng hóa cụ thể khoảng tin cậy 95% (đối chiếu giữa Wald, Wilson Score và Clopper-Pearson) cũng như mức độ chênh lệch nguy cơ tử vong thô giữa các phân nhóm lâm sàng cơ bản.
* **Các bên liên quan:** 
  * **Bác sĩ hồi sức tim mạch và cấp cứu:** Hỗ trợ phân tầng mức độ ưu tiên theo dõi và tiên lượng biên độ rủi ro tử vong.
  * **Nhà nghiên cứu thống kê y sinh:** Lựa chọn công thức ước lượng khoảng tin cậy tối ưu cho dữ liệu nhị thức lệch.
  * **Nhà quản lý y tế:** Tham khảo cơ sở định lượng để phân bổ nguồn lực hồi sức tích cực.

## Câu hỏi

* **Quần thể:**
  * **Đối tượng:** Bệnh nhân nhập viện điều trị nhồi máu cơ tim cấp trong bộ dữ liệu *Myocardial Infarction Complications Database* (thu thập tại Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20, Nga, giai đoạn 1992–1995; tổng cỡ mẫu $N = 1.700$ bệnh án).
  * **Tiêu chí chọn:** Toàn bộ $1.700$ hồ sơ có ghi nhận biến kết cục tử vong nội viện (`LET_IS` hoàn thiện $100\%$). Khi phân tích theo từng yếu tố phân tầng nền, áp dụng phân tích theo trường hợp khả dụng (*available-case*): giữ lại các hồ sơ có dữ liệu hợp lệ ở biến đang xét ($n = 1.692$ cho tuổi; $n = 1.700$ cho giới tính; $n = 1.691$ cho tăng huyết áp; $n = 1.689$ cho đái tháo đường; $n = 1.696$ cho tiền sử nhồi máu cơ tim).
  * **Tiêu chí loại:** Loại trừ cục bộ các bản ghi bị khuyết giá trị (`Khuyết`) tại đúng biến phân tầng đang phân tích.

* **Phơi nhiễm (PECO):** Các đặc điểm nhân khẩu học và tiền sử bệnh lý nền đóng vai trò yếu tố phân tầng lâm sàng tại thời điểm nhập viện, bao gồm:
  1. **Nhóm tuổi (`AGE_GROUP`):** $< 50$ tuổi, $50 - 65$ tuổi, $> 65$ tuổi.
  2. **Giới tính sinh học (`SEX`):** Nữ vs Nam.
  3. **Tiền sử tăng huyết áp (`HTN_GROUP`):** Có THA ($\text{GB} \in \{1, 2, 3\}$) vs Không THA ($\text{GB} = 0$).
  4. **Tiền sử đái tháo đường (`endocr_01`):** Có mắc ($1$) vs Không mắc ($0$).
  5. **Tiền sử nhồi máu cơ tim cũ (`PREV_MI_GROUP`):** Tái phát ($\text{INF\_ANAM} \ge 1$) vs Lần đầu ($\text{INF\_ANAM} = 0$).

* **So sánh:**
  * **Về phân tầng lâm sàng:** Đối chiếu với các phân nhóm tham chiếu có nguy cơ nền thấp hơn tương ứng ($< 50$ tuổi, Nam giới, Không tăng huyết áp, Không mắc đái tháo đường, Nhồi máu cơ tim lần đầu).
  * **Về phương pháp ước lượng thống kê:** Đối chiếu kết quả ước lượng khoảng tin cậy 95% của phương pháp **Wilson Score** với phương pháp xấp xỉ chuẩn truyền thống (**Wald**) và phương pháp chính xác nhị thức (**Clopper-Pearson**).

* **Kết cục:** Tình trạng tử vong nội viện do mọi nguyên nhân (`DEATH_ALL`, biến nhị phân chuyển đổi từ `LET_IS`: $0 = \text{Sống sót}$ khi $\text{LET\_IS} = 0$; $1 = \text{Tử vong}$ khi $\text{LET\_IS} \in \{1, 2, \dots, 7\}$) và phân bố 7 nguyên nhân tử vong chuyên biệt (`LET_IS` từ $1$ đến $7$), đo lường tại thời điểm kết thúc đợt điều trị nội viện, biểu diễn theo tỷ lệ phần trăm ($\%$) và tỷ suất chênh thô ($\text{OR}$).

* **Câu hỏi nghiên cứu:** Trong quần thể $1.700$ bệnh nhân nhập viện vì nhồi máu cơ tim cấp, tỷ lệ tử vong nội viện chung và theo từng phân nhóm lâm sàng (tuổi, giới tính, tăng huyết áp, đái tháo đường, tiền sử nhồi máu cơ tim) nằm trong biên độ ước lượng khoảng tin cậy 95% nào (đối chiếu giữa Wilson Score, Wald và Clopper-Pearson), và mức độ liên quan giữa các yếu tố phơi nhiễm này với nguy cơ tử vong nội viện khác biệt ra sao?

## Giả thuyết và tác động

* **Giả thuyết $H_0$ và $H_a$ (và đại lượng cần ước lượng):**
  * **Phần ước lượng:** Đại lượng cần ước lượng là tỷ lệ tử vong nội viện chung $\hat{p} = k/n$ và khoảng tin cậy 95% ($\alpha = 0,05$) của quần thể. Ngưỡng chấp nhận phương pháp ước lượng: khoảng tin cậy phải đảm bảo không vượt quá biên xác suất $[0, 1]$, phản ánh đúng tính bất đối xứng của phân phối nhị thức khi số biến cố thấp ($k < 20$) và có độ rộng gọn hơn khoảng bảo thủ Clopper-Pearson (tiêu chí mà phương pháp Wilson Score đáp ứng).
  * **Phần kiểm định giả thuyết (áp dụng cho từng yếu tố phân tầng $X$ với mức ý nghĩa $\alpha = 0,05$):**
    * **Giả thuyết không ($H_0$):** Tỷ lệ tử vong nội viện là độc lập với yếu tố phân tầng đang xét (không có sự khác biệt về tỷ lệ tử vong giữa các phân nhóm lâm sàng; $\text{OR} = 1$).
    * **Giả thuyết đối ($H_a$):** Tỷ lệ tử vong nội viện có sự khác biệt có ý nghĩa thống kê giữa các phân nhóm lâm sàng của yếu tố đang xét ($p < 0,05$ trong kiểm định $\chi^2$, và $95\%\text{ CI}_{\text{OR}}$ không chứa giá trị $1$).

* **Tác động kỳ vọng:**
  * **Giá trị ứng dụng:** Cung cấp bằng chứng định lượng giúp nhận diện sớm các nhóm bệnh nhân có tỷ lệ tử vong nội viện cao (như bệnh nhân trên 65 tuổi, bệnh nhân mắc đái tháo đường hoặc nhồi máu cơ tim tái phát) và chỉ ra các nguyên nhân tử vong chiếm tỷ trọng lớn nhất (sốc tim, vỡ tim) để ưu tiên theo dõi huyết động. Đồng thời minh họa tính ưu việt của khoảng tin cậy Wilson Score so với Wald trong phân tích dữ liệu y sinh cỡ mẫu nhỏ/biến cố hiếm.
  * **Giới hạn diễn giải:** Do dữ liệu được thu thập hồi cứu tại một trung tâm trong giai đoạn 1992–1995 (trước khi can thiệp mạch vành qua da hiện đại phổ biến) và các ước lượng $\text{OR}$ mới dừng ở mức phân tích đơn biến (chưa hiệu chỉnh nhiễu đa biến như tuổi tác giữa hai giới), kết quả chỉ phản ánh mối liên quan thống kê quan sát được trong mẫu nghiên cứu, không dùng để kết luận quan hệ nhân quả trực tiếp hay suy rộng nguyên trạng cho thực hành tim mạch hiện đại.