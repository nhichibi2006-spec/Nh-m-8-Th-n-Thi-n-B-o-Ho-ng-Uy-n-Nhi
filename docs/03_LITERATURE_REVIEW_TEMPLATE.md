**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 03. Tổng quan y văn

## Tìm kiếm

* **Chiến lược tìm kiếm (từ khóa, toán tử Boolean, cơ sở dữ liệu, ngày tìm):**

  * **Cơ sở dữ liệu & kho lưu trữ:** PubMed/MEDLINE, Google Scholar, *GigaScience*, UCI Machine Learning Repository, và cổng thông tin chính thức của Tổ chức Y tế Thế giới (WHO) / Hội Tim mạch học Châu Âu (ESC).

  * **Từ khóa & toán tử Boolean:** `("myocardial infarction" OR "acute coronary syndrome") AND ("complications" OR "mortality" OR "risk stratification") AND ("Krasnoyarsk" OR "Golovenkin")` và `("binomial proportion" OR "confidence interval") AND ("Wilson score" OR "Clopper-Pearson" OR "Wald")`.

  * **Ngày thực hiện tìm kiếm & rà soát:** Tháng 10 – Tháng 11/2026.

* **Công cụ AI đã dùng (công cụ, mục đích):** Sử dụng trợ lý AI (Gemini) để hỗ trợ tóm tắt cấu trúc bài báo tiếng Anh dài (Golovenkin et al., 2020), đối chiếu công thức toán học của $3$ phương pháp ước lượng khoảng tin cậy và chuẩn hóa định dạng bảng tổng hợp y văn. Mọi trích dẫn, số liệu và DOI đều được thành viên nhóm trực tiếp đối chiếu lại với toàn văn tài liệu gốc.

* **Cách kiểm chứng trích dẫn (đối chiếu thủ công tác giả, năm, DOI, số liệu gốc):** Mở trực tiếp tệp PDF toàn văn bài báo gốc (*GigaScience*, 2020), bài báo phương pháp luận (*Statistical Science*, 2001), hướng dẫn thực hành lâm sàng (*European Heart Journal*, 2023) và trang công bố dữ liệu gốc trên UCI / University of Leicester; đối chiếu thủ công họ tên tác giả, năm xuất bản, tên tạp chí, mã định danh DOI/URL và kiểm tra chéo các con số thống kê gốc.

## Bằng chứng

### Ma trận bằng chứng

| Tác giả / Năm | Thiết kế | Cỡ mẫu | Phương pháp chính | Kết quả chính | Hạn chế | DOI / Nguồn |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Golovenkin et al. (2020)** (*GigaScience*) | Quan sát hồi cứu (1992–1995 tại BV Krasnoyarsk số 20, Nga) | $N = 1.700$ ($124$ biến) | Học máy không giám sát: Cây chính đàn hồi (ElPiGraph), phân tích giả thời gian và hàm nguy hại tích lũy | Dựng bản đồ quỹ đạo tiến triển bệnh lý; xác định Sốc tim (`LET_IS=1`) và Vỡ tim (`LET_IS=3`) có tỷ suất nguy hại tử vong cao nhất | Chưa báo cáo bảng ước lượng $95\%\text{ CI}$ cho từng phân nhóm nguy cơ lâm sàng cơ bản | `10.1093/gigascience/giaa128` |
| **Golovenkin et al. (2020)** (*Dataset UCI / Leicester*) | Bộ dữ liệu lâm sàng công khai | $N = 1.700$ hồ sơ ($111$ đầu vào, $12$ kết cục, $1$ ID) | Thu thập bệnh án thực tế giai đoạn 1992–1995, mã hóa biến định tính/nhị phân và công bố kèm từ điển biến | Cung cấp dữ liệu chuẩn hóa về tỷ lệ sống sót ($1.429$ ca; $84,06\%$) và tử vong ($271$ ca; $15,94\%$) theo $7$ nguyên nhân | Dữ liệu đơn trung tâm giai đoạn 1992–1995 (trước kỷ nguyên PCI hiện đại), khuyết nhỏ ($< 1\%$) | `10.25392/leicester.data.12045261.v3` |
| **Brown, Cai & DasGupta (2001)** (*Statistical Science*) | Lý thuyết và mô phỏng toán thống kê | Nhiều dải cỡ mẫu $n$ và xác suất $p \in (0, 1)$ | Phân tích xác suất bao phủ và độ rộng kỳ vọng của khoảng Wald, Wilson Score, Agresti-Coull và Clopper-Pearson | Chứng minh Wald bị suy giảm độ bao phủ và lệch cận dưới khi $n$ nhỏ hoặc $p$ gần $0$; đề xuất Wilson Score làm chuẩn mực | Nghiên cứu thuần túy về phương pháp luận toán thống kê | `10.1214/ss/1009213286` |
| **Byrne et al. (2023)** (*European Heart Journal*) | Hướng dẫn thực hành lâm sàng (*2023 ESC Guidelines*) | Tổng hợp bằng chứng đa trung tâm Châu Âu | Phân tích tổng hợp và khuyến cáo phân tầng nguy cơ, xử trí hội chứng vành cấp | Khẳng định tuổi cao, đái tháo đường, tiền sử NMCT cũ và rối loạn huyết động là yếu tố tiên lượng nặng | Áp dụng cho bối cảnh điều trị hiện đại có tái tưới máu mạch vành | `10.1093/eurheartj/ehad191` |
| **WHO (2025 / 2026)** | Báo cáo dịch tễ học y tế công cộng toàn cầu | Dữ liệu giám sát tử vong toàn cầu | Thống kê dịch tễ học mô tả gánh nặng bệnh tim mạch toàn cầu | Bệnh tim mạch gây ra khoảng $19,8$ triệu ca tử vong ($\approx 32\%$ tổng tử vong toàn cầu), NMCT chiếm tỷ trọng chủ đạo | Số liệu cấp độ quần thể vĩ mô, không chi tiết theo biến chứng nội viện | `who.int/health-topics/cardiovascular-diseases` |

## Khoảng trống (điều y văn chưa trả lời)

1. **Khoảng trống trong khai thác bộ dữ liệu Krasnoyarsk (1992–1995):** Nghiên cứu gốc của Golovenkin et al. (2020) khai thác dữ liệu theo hướng học máy không giám sát (ElPiGraph) để tìm quỹ đạo tiến triển bệnh, nhưng chưa cung cấp hệ thống ước lượng điểm kèm khoảng tin cậy $95\%$ cho tỷ lệ tử vong chung, từng nguyên nhân tử vong và từng phân nhóm nguy cơ lâm sàng cơ bản.

2. **Khoảng trống về đối chiếu thực nghiệm các công thức $95\%\text{ CI}$ trên dữ liệu tim mạch lệch:** Việc đối chiếu trực tiếp hiệu năng (cận dưới, cận trên, độ rộng khoảng) giữa Wald, Wilson Score và Clopper-Pearson ngay trên các phân nhóm tử vong hiếm của bệnh nhân nhồi máu cơ tim (như nhóm tuổi $< 50$ với $k = 7$ hay thuyên tắc huyết khối với $k = 12$) chưa được trình bày tường minh trong các tài liệu ứng dụng trên tập dữ liệu này.

3. **Khoảng trống về kiểm định suy diễn và nhận diện yếu tố gây nhiễu:** Chưa có phân tích kết hợp kiểm định độc lập $\chi^2$ và tỷ suất chênh $\text{OR}$ (kèm thảo luận về nhiễu tuổi tác giữa hai giới và hiệu chỉnh đa kiểm định Bonferroni) để làm rõ mức độ liên quan thô của từng yếu tố bệnh nền đối với kết cục tử vong nội viện.

## Tiêu chí đạt

* \[x\] **100% trích dẫn đã mở nguồn gốc để kiểm tra:** Đã đối chiếu trực tiếp toàn văn PDF của Golovenkin et al., 2020; Brown et al., 2001; ESC Guidelines 2023 và báo cáo của WHO.

* \[x\] **Có DOI khi tài liệu có DOI:** Đã ghi đầy đủ mã DOI chuẩn cho các bài báo tạp chí và kho dữ liệu *GigaScience*, *Statistical Science*, *European Heart Journal*, University of Leicester.

## Lỗi thường gặp

* **Chép trích dẫn do AI sinh ra:** *(Đã tránh: loại bỏ hoàn toàn các đường link rác/tham số truy vết và kiểm tra từng tên tác giả, năm, số trang trên bài báo gốc).*

* **Trích số liệu từ tóm tắt mà không đọc bài:** *(Đã tránh: đọc trực tiếp nội dung chi tiết, Bảng 1 và phần Methods/Results của bài báo GigaScience 2020 để xác minh cấu trúc* $124$ *cột, quy trình xử lý khuyết và phân bố biến chứng).*