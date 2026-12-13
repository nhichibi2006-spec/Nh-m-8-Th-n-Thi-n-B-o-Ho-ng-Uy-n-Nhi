**ĐẠI HỌC BÁCH KHOA HÀ NỘI – TRƯỜNG ĐIỆN – ĐIỆN TỬ**

# AI USAGE DECLARATION

| Thông tin chung | Chi tiết |
| :--- | :--- |
| **Đề tài nghiên cứu:** | Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim |
| **Học phần:** | Phương pháp thống kê dữ liệu y sinh |
| **Nhóm thực hiện:** | Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo |
| **Giảng viên hướng dẫn:** | TS. Trần Anh Vũ – Th.S Hoàng Quang Huy |

## 1. Nguyên tắc sử dụng và cam kết liêm chính học thuật

Trong quá trình thực hiện đề tài *"Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim"* trên bộ dữ liệu lâm sàng *Myocardial Infarction Complications Database* ($N = 1.700$), nhóm thực hiện đã sử dụng có trách nhiệm các công cụ Trí tuệ nhân tạo tạo sinh (*Generative AI*) nhằm hỗ trợ kỹ thuật, tra cứu tài liệu và chuẩn hóa văn phong học thuật. Nhóm cam kết tuyệt đối không dùng AI để ngụy tạo số liệu, không để AI tự ý tính toán thay kết quả thống kê chính thức, và chịu trách nhiệm hoàn toàn đối với tính chính xác của mọi con số, công thức và lập luận trong báo cáo.

## 2. Danh mục công cụ AI đã sử dụng và mục đích cụ thể

| Công cụ AI | Phạm vi & Giai đoạn áp dụng | Mục đích sử dụng cụ thể | Mức độ can thiệp |
| :--- | :--- | :--- | :--- |
| **Google Gemini** (*Gemini Apps*) | Tất cả các giai đoạn: Tổng quan y văn, thiết kế Excel, phân tích kết quả, biên tập báo cáo & Poster. | • Tóm tắt cấu trúc bài báo gốc tiếng Anh (Golovenkin et al., 2020; Brown et al., 2001).<br>• Gợi ý cú pháp công thức Excel (`IF` lồng nhau, `NORM.S.INV`, `BETA.INV`, `CHISQ.TEST`) và script Python đối chiếu.<br>• Rà soát văn phong học thuật, định dạng bảng biểu và chuyển đổi tài liệu sang Markdown (`.md`). | Hỗ trợ kỹ thuật & biên tập (Con người kiểm soát $100\%$ số liệu gốc). |
| **ChatGPT** (*OpenAI*) | Giai đoạn khởi đầu: Tìm ý tưởng nghiên cứu, xây dựng cấu trúc PECO và gợi ý từ khóa tìm kiếm. | • Đề xuất hướng tiếp cận bài toán ước lượng khoảng tin cậy tỷ lệ tử vong và phân tầng nguy cơ.<br>• Gợi ý các chuỗi từ khóa Boolean để tra cứu y văn trên PubMed và Google Scholar.<br>• Lên dàn ý khung cho phần đặt vấn đề và mô phỏng câu hỏi phản biện. | Gợi ý ý tưởng & cấu trúc khung ban đầu. |
| **Claude** (*Anthropic*) | Giai đoạn tổng hợp y văn & kiểm tra ngữ pháp, diễn đạt chuyên ngành y sinh. | • Đối chiếu diễn giải thuật ngữ thống kê y sinh tiếng Anh – tiếng Việt (Wilson Score, Clopper-Pearson, Odds Ratio, Confounding).<br>• Kiểm tra lỗi chính tả, ngữ pháp và tính mạch lạc trong phần biện luận yếu tố gây nhiễu tuổi tác và hiệu chỉnh Bonferroni. | Hiệu đính ngôn ngữ & đối chiếu thuật ngữ. |

## 3. Phương pháp con người kiểm chứng lại đầu ra (Human Verification)

Mọi nội dung, công thức và thông tin do ChatGPT, Gemini và Claude gợi ý đều trải qua quy trình kiểm chứng $4$ bước độc lập bởi hai thành viên nhóm:

1. **Kiểm chứng trên dữ liệu thực tế bằng Excel & PivotTable:** Toàn bộ số đếm ca bệnh ($N = 1.700$, $271$ ca tử vong, $1.429$ ca sống sót) và mẫu số từng phân nhóm nguy cơ ($n = 1.689$ đến $1.700$) được nhóm tự trích xuất trực tiếp từ tệp dữ liệu gốc `Dataset Myocardial infarction complications.xlsx` bằng PivotTable và hệ thống công thức động trên Excel, tuyệt đối không lấy số liệu do AI tự sinh.
2. **Kiểm tra chéo công thức toán thống kê với giáo trình & tài liệu chuẩn:** Các công thức ước lượng khoảng tin cậy $95\%$ (Wald, Wilson Score, Clopper-Pearson qua hàm `BETA.INV`), kiểm định Khi bình phương ($\chi^2$) và tỷ suất chênh Woolf ($\text{OR}$) được đối chiếu từng tham số với giáo trình *Phương pháp thống kê dữ liệu y sinh* và bài báo gốc của Brown, Cai & DasGupta (2001).
3. **Xác minh thủ công $100\%$ tài liệu trích dẫn và mã DOI:** Nhóm trực tiếp tải và đọc toàn văn PDF của các nguồn trích dẫn (Golovenkin et al., 2020 trên *GigaScience*; Hướng dẫn ESC 2023; báo cáo WHO; kho dữ liệu UCI/University of Leicester DOI: `10.25392/leicester.data.12045261.v3`) để kiểm tra họ tên tác giả, năm xuất bản, số trang và số liệu gốc.
4. **Chạy lại độc lập trên hai máy tính cá nhân (*Cross-Validation*):** Hai thành viên Hoàng Đỗ Uyển Nhi và Thân Thiên Bảo tự chạy lại độc lập toàn bộ workbook Excel trên hai máy tính Windows khác nhau để đảm bảo các công thức không bị lỗi tham chiếu và kết quả trùng khớp $100\%$.

## 4. Những hạn chế và sai sót của AI mà nhóm đã phát hiện & khắc phục

Trong quá trình sử dụng các công cụ AI, nhóm đã trực tiếp phát hiện và xử lý kịp thời $4$ nhóm sai sót điển hình sau:

1. **Ảo giác số liệu và trích dẫn (*Hallucination*):** Ở giai đoạn đầu tìm y văn, ChatGPT từng gợi ý một số số liệu tỷ lệ tử vong nhồi máu cơ tim chung chung không khớp với bộ dữ liệu Krasnoyarsk hoặc tạo đường link tham khảo có tham số truy vết không chính xác. Nhóm đã loại bỏ hoàn toàn các thông tin này và chỉ dùng số liệu trích xuất từ bài báo gốc có mã DOI xác thực.
2. **Sai lệch cú pháp hàm thống kê trong Excel:** Khi gợi ý công thức tính khoảng tin cậy chính xác Clopper-Pearson trên Excel, AI ban đầu viết nhầm tham số bậc tự do của hàm `BETA.INV` ở biên dưới $k = 0$ và biên trên $k = n$. Nhóm đã tra cứu tài liệu hướng dẫn hàm của Microsoft Excel để chuẩn hóa lại đúng công thức `BETA.INV(0.025, k, n - k + 1)` và `BETA.INV(0.975, k + 1, n - k)`.
3. **Bỏ qua dữ liệu khuyết cục bộ và yếu tố gây nhiễu lâm sàng:** Các bản nháp phân tích do AI gợi ý ban đầu thường mặc định chia tỷ lệ trên tổng mẫu $N = 1.700$ thay vì loại trừ cục bộ các bản ghi khuyết ($8$ ca tuổi, $9$ ca tăng huyết áp, $11$ ca đái tháo đường, $4$ ca tiền sử NMCT), đồng thời chưa tự nhận diện được biến gây nhiễu tuổi tác giữa nữ giới ($67,6$ tuổi) và nam giới ($58,4$ tuổi). Nhóm đã chủ động thiết lập quy tắc lọc nhãn `"Khuyết"` trên PivotTable và bổ sung phần biện luận nhiễu tuổi tác cũng như hiệu chỉnh đa kiểm định Bonferroni ($\alpha = 0,01$).
4. **Nhầm lẫn điều kiện ngưỡng phân tầng tuổi ở bản nháp sơ bộ:** Trong quá trình chuyển đổi công thức Excel sang văn bản mô tả, bản nháp ban đầu xuất hiện sai lệch số đếm ở nhóm tuổi ($< 50$ tuổi và $50–65$ tuổi bị ghi nhầm thành $259$ và $814$). Qua đối chiếu lại với PivotTable gốc, nhóm đã phát hiện và hiệu chỉnh toàn bộ về con số chính xác là $221$ ca ($< 50$ tuổi) và $852$ ca ($50–65$ tuổi).