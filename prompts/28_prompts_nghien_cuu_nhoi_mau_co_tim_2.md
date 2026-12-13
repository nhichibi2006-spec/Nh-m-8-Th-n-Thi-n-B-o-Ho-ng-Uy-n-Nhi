**ĐẠI HỌC BÁCH KHOA HÀ NỘI – TRƯỜNG ĐIỆN – ĐIỆN TỬ**

# CÂU LỆNH (PROMPTS)

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim
* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo
* **GVHD:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

---

## GIAI ĐOẠN 1: TÌM KIẾM PAPER & TỔNG QUAN Y VĂN

### 1. Tìm từ khóa & truy vấn Boolean
> Cho tôi 5 chuỗi truy vấn tìm kiếm chuẩn Boolean (kết hợp từ khóa tiếng Anh và toán tử `AND`/`OR`) để tìm bài báo khoa học trên PubMed, Google Scholar và *GigaScience* về tỷ lệ tử vong nội viện, phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim cấp (*Myocardial Infarction*) và phương pháp ước lượng khoảng tin cậy cho tỷ lệ nhị thức (Wilson Score, Clopper-Pearson, Wald).

### 2. Tóm tắt cấu trúc bài báo gốc (Golovenkin et al., 2020)
> Hãy tóm tắt cấu trúc chính, cỡ mẫu, phương pháp tiếp cận và kết quả cốt lõi về tỷ lệ tử vong nội viện trong bài báo của Golovenkin và cộng sự (2020) trên tạp chí *GigaScience* về bộ dữ liệu *Myocardial Infarction Complications Database* ($N = 1.700$).

### 3. Tìm cơ sở lý thuyết toán thống kê cho Wilson Score
> Giải thích ngắn gọn luận điểm chính của bài báo *Interval Estimation for a Binomial Proportion* (Brown, Cai & DasGupta, 2001) về lý do tại sao khoảng tin cậy Wald bị lệch biên và suy giảm xác suất bao phủ khi cỡ mẫu nhỏ hoặc biến cố hiếm, đồng thời chứng minh tính ưu việt của phương pháp Wilson Score.

### 4. Lập bảng ma trận tổng hợp y văn
> Lập bảng ma trận tổng quan y văn gồm các cột: Tác giả/Năm, Thiết kế nghiên cứu, Cỡ mẫu, Phương pháp chính, Kết quả chính, Hạn chế và Mã DOI cho $5$ tài liệu liên quan đến nhồi máu cơ tim cấp (Golovenkin et al., 2020; Brown et al., 2001; Hướng dẫn ESC 2023; Báo cáo dịch tễ tim mạch toàn cầu của WHO).

---

## GIAI ĐOẠN 2: THIẾT KẾ NGHIÊN CỨU & CÂU HỎI LÂM SÀNG PECO

### 5. Xây dựng khung PECO chuẩn y sinh
> Hãy trình bày câu hỏi nghiên cứu cho đề tài *"Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim"* theo cấu trúc PECO (*Population, Exposure, Comparator, Outcome*) dựa trên bộ dữ liệu $1.700$ bệnh nhân nhập viện, so sánh giữa $3$ phương pháp ước lượng $95\%\text{ CI}$ (Wilson Score, Wald, Clopper-Pearson).

### 6. Phát biểu cặp giả thuyết thống kê ($H_0$, $H_a$)
> Viết cặp giả thuyết không ($H_0$) và giả thuyết đối ($H_a$) cho hai phần của nghiên cứu: (1) Tiêu chuẩn lựa chọn phương pháp ước lượng khoảng tin cậy $95\%$ tối ưu cho tỷ lệ tử vong nội viện; (2) Kiểm định mối liên quan giữa $5$ yếu tố phân tầng lâm sàng (tuổi, giới tính, tăng huyết áp, đái tháo đường, tiền sử NMCT) với nguy cơ tử vong.

### 7. Xác định tiêu chí chọn và tiêu chí loại
> Đề xuất cách trình bày tiêu chí chọn mẫu và tiêu chí loại trừ theo phương pháp phân tích trường hợp khả dụng (*Available-case analysis*) khi biến kết cục `LET_IS` hoàn thiện $100\%$ ($N = 1.700$) nhưng các biến phân tầng nền bị khuyết một tỷ lệ nhỏ dưới $1\%$.

### 8. Nêu giá trị ứng dụng và giới hạn diễn giải
> Phân tích giá trị ứng dụng thực tiễn của việc báo cáo khoảng tin cậy $95\%$ phân tầng theo nguy cơ đối với bác sĩ hồi sức tim mạch, đồng thời chỉ rõ $3$ giới hạn diễn giải khi sử dụng dữ liệu hồi cứu giai đoạn 1992–1995 (trước kỷ nguyên can thiệp mạch vành qua da PCI).

---

## GIAI ĐOẠN 3: KIỂM TOÁN & LÀM SẠCH DỮ LIỆU

### 9. Đánh giá chất lượng dữ liệu & cơ chế khuyết (MCAR/MAR/MNAR)
> Trong bộ dữ liệu $1.700$ bệnh nhân nhồi máu cơ tim, các biến tiền sử như đái tháo đường khuyết $11$ ca ($0,65\%$), tăng huyết áp khuyết $9$ ca ($0,53\%$), tuổi khuyết $8$ ca ($0,47\%$). Hãy lập luận cơ chế dữ liệu thiếu thuộc loại nào (MCAR, MAR hay MNAR) trong bối cảnh hồ sơ cấp cứu hồi cứu và giải thích tại sao không cần điền khuyết nhân tạo.

### 10. Viết công thức Excel phân tầng và gắn nhãn khuyết
> Viết các công thức Excel dùng hàm `IF` lồng nhau để: (1) Nhị phân hóa biến kết cục `LET_IS` thành `DEATH_ALL` ($0 = \text{sống sót}$, $1 = \text{tử vong}$); (2) Phân nhóm tuổi `AGE` thành $3$ tầng (`< 50 tuổi`, `50 - 65 tuổi`, `> 65 tuổi`) và tự động gắn nhãn `'Khuyết'` nếu ô trống.

### 11. Kiểm tra dữ liệu ngoại lai (Outliers)
> Hướng dẫn cách kiểm tra giá trị ngoại lai và lỗi nhập liệu trên Excel cho biến định lượng liên tục (`AGE`) và các biến định tính mã hóa nhị phân (`SEX`, `GB`, `endocr_01`, `INF_ANAM`, `LET_IS`) trước khi chạy PivotTable.

### 12. Mô tả bộ dữ liệu theo nguyên tắc FAIR
> Trình bày hồ sơ kiểm toán bộ dữ liệu *Myocardial Infarction Complications Database* (DOI: `10.25392/leicester.data.12045261.v3`, giấy phép CC BY 4.0) theo $4$ tiêu chuẩn dữ liệu khoa học FAIR (*Findable, Accessible, Interoperable, Reusable*).

---

## GIAI ĐOẠN 4: TÍNH TOÁN KHOẢNG TIN CẬY 95%

### 13. Hệ thống hóa công thức toán học 3 loại $95\%\text{ CI}$
> Viết công thức toán học chuẩn và giải thích từng tham số cho $3$ phương pháp ước lượng khoảng tin cậy $95\%$ của tỷ lệ nhị thức $\hat{p} = k/n$: khoảng xấp xỉ chuẩn Wald, khoảng Wilson Score và khoảng chính xác Clopper-Pearson.

### 14. Chuyển đổi công thức $95\%\text{ CI}$ sang hàm Excel
> Cho biết công thức Excel chính xác để tính cận dưới và cận trên của khoảng tin cậy $95\%$ cho Wilson Score (dùng `NORM.S.INV(0.975)`) và Clopper-Pearson (dùng hàm nghịch đảo phân phối Beta `BETA.INV`) từ hai ô chứa số ca tử vong $k$ và tổng cỡ mẫu $n$.

### 15. So sánh thực nghiệm 3 khoảng tin cậy trên phân nhóm biến cố hiếm
> Phân tích sự khác biệt về cận dưới, cận trên và độ rộng khoảng tin cậy $95\%$ giữa Wald, Wilson Score và Clopper-Pearson trên hai phân nhóm có số biến cố thấp: nhóm tuổi `< 50 tuổi` ($k = 7, n = 221$) và nguyên nhân tử vong do thuyên tắc huyết khối ($k = 12, n = 1.700$).

### 16. Giải thích lý do chọn Wilson Score làm chuẩn mực chính
> Viết một đoạn lập luận súc tích giải thích tại sao nghiên cứu lựa chọn Wilson Score làm phương pháp ước lượng chính thức thay vì Wald (bị tụt cận dưới sát $0$ khi $k$ nhỏ) hay Clopper-Pearson (quá bảo thủ và làm rộng khoảng ước lượng không cần thiết).

---

## GIAI ĐOẠN 5: KIỂM ĐỊNH GIẢ THUYẾT, CỠ HIỆU ỨNG & KIỂM SOÁT NHIỄU

### 17. Hướng dẫn kiểm định Khi bình phương ($\chi^2$) và điều kiện Cochran
> Hướng dẫn các bước tính bảng tần số kỳ vọng $E_{ij}$, kiểm tra tiêu chuẩn Cochran ($E_{ij} \ge 5$) và xuất giá trị $p$-value, thống kê $\chi^2$ bằng hàm `CHISQ.TEST` và `CHISQ.INV.RT` trên Excel cho bảng tần số chéo $r \times c$.

### 18. Tính Tỷ suất chênh (Odds Ratio) và $95\%\text{ CI}$ Woolf
> Viết công thức tính Tỷ suất chênh thô ($\text{OR}$) và khoảng tin cậy $95\%$ theo phương pháp Woolf cho bảng tiếp liên $2 \times 2$, kèm cách diễn giải ý nghĩa lâm sàng khi $\text{OR} = 9,61$ ở nhóm trên $65$ tuổi so với nhóm dưới $50$ tuổi.

### 19. Áp dụng hiệu chỉnh đa kiểm định Bonferroni
> Khi kiểm định đồng thời $m = 5$ yếu tố nguy cơ lâm sàng với mức ý nghĩa ban đầu $\alpha = 0,05$, hãy tính ngưỡng ý nghĩa sau hiệu chỉnh Bonferroni và đánh giá lại mức độ vững chắc thống kê của biến Tăng huyết áp ($p = 0,011$) so với $4$ biến còn lại ($p < 0,001$).

### 20. Biện luận yếu tố gây nhiễu (Confounding) tuổi tác giữa hai giới
> Trong mẫu nghiên cứu, tỷ lệ tử vong ở nữ giới cao hơn nam giới ($\text{OR} = 1,91; p < 0,001$), nhưng độ tuổi trung bình của nữ là $67,6$ tuổi so với $58,4$ tuổi ở nam. Hãy viết đoạn biện luận chỉ ra vai trò gây nhiễu của biến tuổi tác và đề xuất hướng tính Mantel-Haenszel Odds Ratio ($\text{OR}_{\text{MH}}$) để kiểm soát nhiễu.

---

## GIAI ĐOẠN 6: TRỰC QUAN HÓA DỮ LIỆU & LẬP TRÌNH KIỂM CHỨNG

### 21. Thiết kế biểu đồ khoa học trên Excel
> Hướng dẫn cách vẽ biểu đồ cột hiển thị tỷ lệ tử vong phân tầng kèm thanh sai số bất đối xứng (*Custom Error Bars*) biểu diễn chính xác cận dưới và cận trên của khoảng tin cậy $95\%$ Wilson Score trên Excel.

### 22. Viết script Python kiểm chứng chéo kết quả Excel
> Viết một đoạn code Python sử dụng thư viện `pandas`, `scipy.stats` và `statsmodels` để đọc file dữ liệu nhồi máu cơ tim, tính lại toàn bộ khoảng tin cậy $95\%$ (Wilson, Wald, Clopper-Pearson), kiểm định $\chi^2$ và $\text{OR}$ nhằm đối chiếu chéo $100\%$ với bảng tính Excel.

### 23. Vẽ biểu đồ Forest Plot bằng Matplotlib
> Viết code Python dùng `matplotlib` để vẽ biểu đồ Forest Plot trực quan hóa Tỷ suất chênh ($\text{OR}$) và khoảng tin cậy $95\%$ của $5$ yếu tố nguy cơ tử vong nội viện kèm đường tham chiếu dọc tại $\text{OR} = 1$.

### 24. Tạo quy tắc kiểm soát lỗi & tái lập kết quả (Reproducibility)
> Thiết kế các công thức kiểm tra tổng tự động (*Check Sum*) trên bảng tính Excel và quy ước quản lý phiên bản Git (`data:`, `analysis:`, `docs:`) để đảm bảo bất kỳ thành viên nào cũng có thể chạy lại và đối chiếu số liệu mà không bị lệch.

---

## GIAI ĐOẠN 7: HOÀN THIỆN BÁO CÁO, POSTER & PHẢN BIỆN

### 25. Viết tóm tắt (Abstract) chuẩn cấu trúc IMRaD
> Viết phần Tóm tắt (*Abstract*) dài khoảng $200–250$ từ theo cấu trúc IMRaD (Bối cảnh, Phương pháp, Kết quả, Kết luận) cho đề tài ước lượng khoảng tin cậy $95\%$ tỷ lệ tử vong trên $1.700$ bệnh nhân nhồi máu cơ tim.

### 26. Rút gọn nội dung đưa lên Poster khoa học
> Cô đọng phần Phương pháp nghiên cứu và Kết quả chính thành các gạch đầu dòng ngắn gọn, súc tích, giàu con số định lượng để trình bày trên Poster khoa học khổ A0/A1.

### 27. Soạn phần Tổng kết bài học & Hướng phát triển
> Giúp tôi viết phần tổng kết phản tư sau dự án, bao gồm: các bài học rút ra khi xử lý dữ liệu khuyết và lệch biên khoảng tin cậy, cùng đề xuất nâng cấp lên mô hình hồi quy logistic đa biến để tính *Adjusted OR* trong nghiên cứu tiếp theo.

### 28. Mô phỏng câu hỏi phản biện từ Hội đồng / Giảng viên
> Hãy đóng vai giảng viên hướng dẫn bộ môn Phương pháp thống kê dữ liệu y sinh, đặt ra $5$ câu hỏi phản biện hóc búa nhất về đề tài này (xoay quanh cách chọn công thức CI, xử lý dữ liệu khuyết, hiệu chỉnh đa kiểm định và nhiễu tuổi tác) kèm gợi ý trả lời thuyết phục.