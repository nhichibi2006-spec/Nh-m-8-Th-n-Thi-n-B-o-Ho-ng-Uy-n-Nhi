**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 02. Kiểm toán dữ liệu

## Danh mục và nguồn gốc

* **Danh mục dữ liệu (tệp, định dạng, dung lượng, số bản ghi, số biến):**

  * **Tệp dữ liệu gốc:** `Dataset Myocardial infarction complications.xlsx` (định dạng bảng tính Excel `.xlsx`, dung lượng khoảng $720\text{ KB}$, gồm $1.700$ bản ghi bệnh nhân tương ứng $1.700$ hàng dữ liệu và $124$ cột thuộc tính: $1$ cột định danh `ID`, $111$ biến đầu vào lâm sàng/xét nghiệm/tiền sử, và $12$ biến kết cục biến chứng).

  * **Tệp phân tích & trích xuất:** Bảng làm sạch trích xuất $7$ biến cốt lõi (`ID`, `AGE`, `SEX`, `INF_ANAM`, `GB`, `endocr_01`, `LET_IS`) cùng $4$ biến phân tầng dẫn xuất (`DEATH_ALL`, `AGE_GROUP`, `HTN_GROUP`, `PREV_MI_GROUP`), đi kèm các sheet tổng hợp `PivotTable`, `Ket_Qua_95CI` và `Kiem_dinh_Chi2_OR`.

* **Nguồn gốc (nơi thu thập, thời gian, cách lấy):**

  * **Nơi thu thập:** Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20 mang tên I.S. Berzon, Liên bang Nga.

  * **Thời gian thu thập:** Giai đoạn từ năm 1992 đến năm 1995.

  * **Cách lấy:** Tải công khai từ kho lưu trữ dữ liệu học máy UCI (*UCI Machine Learning Repository – ID 579*) và kho dữ liệu khoa học University of Leicester / GigaDB, được công bố kèm bài báo của nhóm tác giả Sergey E. Golovenkin và cộng sự (2020).

* **Giấy phép và quyền phân phối lại:**

  * **Giấy phép:** Giấy phép mở *Creative Commons Attribution 4.0 International (CC BY 4.0)*, cho phép tự do sử dụng, chia sẻ và phân tích lại cho mục đích nghiên cứu/giáo dục với điều kiện trích dẫn đầy đủ nguồn tác giả gốc (Golovenkin et al., 2020).

  * **Thỏa thuận sử dụng dữ liệu (DUA):** Không áp dụng — dữ liệu đã được công bố công khai trên kho lưu trữ mở UCI/GigaDB, không yêu cầu ký kết DUA riêng biệt.

* **Tình trạng ẩn danh:** Toàn bộ thông tin định danh cá nhân trực tiếp (họ tên, số hồ sơ bệnh án gốc, ngày sinh chính xác, địa chỉ cư trú) đã được nhóm tác giả bệnh viện và Đại học Leicester loại bỏ hoàn toàn trước khi công bố. Mỗi bệnh án chỉ được gắn một mã số thứ tự ngẫu nhiên (`ID` từ $1$ đến $1.700$), đảm bảo tuân thủ nguyên tắc bảo mật thông tin y tế.

## FAIR

* **Findable (định danh, DOI, mô tả):** Bộ dữ liệu có mã định danh vĩnh viễn DOI: `10.25392/leicester.data.12045261.v3` (kho lưu trữ University of Leicester), đồng thời được lập chỉ mục trên UCI Machine Learning Repository và GigaDB (`http://dx.doi.org/10.5524/100819`) kèm bảng mô tả chi tiết ý nghĩa $124$ biến số.

* **Accessible (cách truy cập, điều kiện):** Truy cập mở trực tuyến qua giao thức HTTPS từ kho lưu trữ UCI/GigaDB/Leicester mà không cần đăng ký tài khoản hay xin cấp quyền đặc biệt.

* **Interoperable (định dạng mở, đơn vị, từ điển biến):** Dữ liệu phân phối gốc ở định dạng chuẩn `.csv` (UTF-8) và `.xlsx`, sử dụng mã hóa số nguyên cho các biến định tính/nhị phân ($0/1$) và đơn vị đo lường y khoa chuẩn quốc tế (tuổi tính theo năm; huyết áp tính theo $\text{mmHg}$; điện giải máu tính theo $\text{mmol/L}$). Từ điển biến số được ánh xạ thống nhất với tài liệu gốc của Golovenkin et al. (2020).

* **Reusable (siêu dữ liệu, điều kiện tái sử dụng):** Có đầy đủ siêu dữ liệu mô tả bối cảnh lâm sàng, quy ước mã hóa biến và bài báo phương pháp luận đi kèm trên tạp chí *GigaScience* (2020), cho phép tái sử dụng và đối chiếu kết quả minh bạch theo giấy phép CC BY 4.0.

## Chất lượng

* **Dữ liệu thiếu (tỷ lệ theo biến, cơ chế MCAR, MAR, MNAR và căn cứ):**

  * **Tỷ lệ khuyết trên 7 biến nghiên cứu ($N = 1.700$):** `ID`, `SEX` và `LET_IS` khuyết $0/1.700$ ($0,00\%$ — hoàn thiện $100\%$); `INF_ANAM` khuyết $4/1.700$ ($0,24\%$, còn $n = 1.696$); `AGE` khuyết $8/1.700$ ($0,47\%$, còn $n = 1.692$); `GB` khuyết $9/1.700$ ($0,53\%$, còn $n = 1.691$); `endocr_01` khuyết $11/1.700$ ($0,65\%$, còn $n = 1.689$).

  * **Cơ chế khuyết và căn cứ:** Dữ liệu thiếu thuộc cơ chế **MAR** (*Missing At Random*) — việc thiếu thông tin tiền sử bệnh nền (`GB`, `endocr_01`, `INF_ANAM`) hoặc tuổi trong hồ sơ cấp cứu hồi cứu thường xảy ra ở những bệnh nhân nhập viện trong tình trạng nguy kịch/hôn mê hoặc không có người thân đi cùng để khai thác bệnh sử, chứ không phải do giá trị của chính biến đó bị che giấu có chủ đích (MNAR). Do tỷ lệ khuyết cực thấp ($< 0,7\%$ ở mọi biến), nghiên cứu áp dụng phương pháp phân tích theo trường hợp khả dụng (*Available-case analysis*) thay vì điền khuyết nhân tạo.

* **Ngoại lai và lỗi thiết bị (cách phát hiện và quyết định xử lý):** Kiểm tra miền giá trị cực trị (`MIN`, `MAX`) và kiểm tra tính hợp lệ của mã phân loại bằng bộ lọc Excel Filter và PivotTable. Các biến định tính/nhị phân không có giá trị ngoài miền mã hóa; biến liên tục `AGE` nằm trong khoảng hợp lý về mặt sinh học (từ $26$ đến $92$ tuổi), không ghi nhận lỗi nhập liệu phi lý nên giữ nguyên toàn bộ giá trị quan sát hợp lệ.

* **Nhật ký làm sạch (mỗi quy tắc, số bản ghi bị ảnh hưởng):**

  1. **Quy tắc 1 – Trích lọc cột biến:** Rút gọn từ $124$ cột gốc xuống $7$ cột biến nghiên cứu cốt lõi trên sheet dữ liệu sạch ($1.700$ hàng, $0$ bản ghi bị xóa).

  2. **Quy tắc 2 – Nhị phân hóa biến kết cục (`DEATH_ALL`):** Áp dụng `=IF(G2=0, 0, 1)` trên $1.700$ bản ghi $\rightarrow$ phân loại chính xác $1.429$ ca sống sót ($0$) và $271$ ca tử vong ($1$).

  3. **Quy tắc 3 – Gắn nhãn khuyết và phân tầng tuổi (`AGE_GROUP`):** Áp dụng `=IF(B2="", "Khuyết", IF(B2<50, "< 50 tuổi", IF(B2<=65, "50 - 65 tuổi", "> 65 tuổi")))` $\rightarrow$ gắn nhãn `"Khuyết"` cho $8$ bản ghi; phân loại $221$ ca $< 50$ tuổi, $852$ ca $50 - 65$ tuổi và $619$ ca $> 65$ tuổi ($n = 1.692$).

  4. **Quy tắc 4 – Gắn nhãn khuyết và phân tầng tăng huyết áp (`HTN_GROUP`):** Áp dụng `=IF(E2="", "Khuyết", IF(E2=0, "Không THA", "Có THA"))` $\rightarrow$ gắn nhãn `"Khuyết"` cho $9$ bản ghi; phân loại $605$ ca `"Không THA"` và $1.086$ ca `"Có THA"` ($n = 1.691$).

  5. **Quy tắc 5 – Gắn nhãn khuyết và phân tầng tiền sử NMCT (`PREV_MI_GROUP`):** Áp dụng `=IF(D2="", "Khuyết", IF(D2=0, "Lần đầu", "Tái phát (>=1)"))` $\rightarrow$ gắn nhãn `"Khuyết"` cho $4$ bản ghi; phân loại $1.060$ ca `"Lần đầu"` và $636$ ca `"Tái phát (>=1)"` ($n = 1.696$).

  6. **Quy tắc 6 – Lọc dữ liệu khuyết cục bộ qua PivotTable:** Loại trừ nhãn `"Khuyết"` (hoặc `(blank)` đối với `endocr_01` khuyết $11$ bản ghi) để tính toán chính xác mẫu số $n$ cho từng yếu tố nguy cơ.

## Tiêu chí đạt

* [x] **Mọi quyết định làm sạch truy vết được tới mã:** Toàn bộ quy tắc lọc, gắn nhãn `"Khuyết"` và phân nhóm đều được ghi lại đầy đủ bằng công thức Excel trong nhật ký làm sạch và bảng PivotTable.

* [x] **Từ điển dữ liệu khớp tên cột:** Các biến gốc `ID`, `AGE`, `SEX`, `INF_ANAM`, `GB`, `endocr_01`, `LET_IS` và các biến dẫn xuất `DEATH_ALL`, `AGE_GROUP`, `HTN_GROUP`, `PREV_MI_GROUP` khớp $100\%$ giữa file Excel và tài liệu mô tả.

## Lỗi thường gặp

* **Xoá ngoại lai không ghi lý do:** *(Đã tránh: rà soát `MIN`/`MAX` của biến `AGE` nằm trong khoảng $26–92$ tuổi, hoàn toàn hợp lệ về mặt sinh học nên giữ nguyên $100\%$ bản ghi).*

* **Coi dữ liệu tải được là dữ liệu được phép phân phối lại:** *(Đã tránh: xác minh rõ nguồn dữ liệu từ UCI/GigaDB phát hành theo giấy phép mở CC BY 4.0 và trích dẫn đầy đủ nguồn tác giả gốc Golovenkin et al., 2020).*