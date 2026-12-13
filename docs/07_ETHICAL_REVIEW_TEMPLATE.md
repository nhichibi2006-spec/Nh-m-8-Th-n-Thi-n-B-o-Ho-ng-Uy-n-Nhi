**ĐẠI HỌC BÁCH KHOA HÀ NỘI**

**TRƯỜNG ĐIỆN – ĐIỆN TỬ**

* **Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim

* **Nhóm thực hiện:** Hoàng Đỗ Uyển Nhi – Thân Thiên Bảo

* **Giảng viên hướng dẫn:** TS. Trần Anh Vũ – Th.S Hoàng Quang Huy

# 07. Đánh giá đạo đức

## Phần A. Sàng lọc

* **Có dữ liệu về người không (loại dữ liệu):** Có. Bộ dữ liệu *Myocardial Infarction Complications Database* là dữ liệu bệnh án hồi cứu thực tế của $N = 1.700$ bệnh nhân nhập viện điều trị nhồi máu cơ tim cấp tại Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20 (Liên bang Nga) giai đoạn 1992–1995.

* **Quyền sử dụng và chấp thuận (giấy phép, hội đồng đạo đức, chấp thuận tham gia):** Bộ dữ liệu được nhóm tác giả Golovenkin và cộng sự (2020) công bố mở trên UCI Machine Learning Repository và University of Leicester / GigaDB (DOI: `10.25392/leicester.data.12045261.v3`) theo giấy phép CC BY 4.0. Dữ liệu gốc đã được cơ quan chủ quản tại Nga cùng nhóm nghiên cứu quốc tế phê duyệt công bố công khai dưới dạng dữ liệu thứ cấp đã khử định danh; nhóm sinh viên không tiếp xúc trực tiếp với người bệnh.

* **Nguy cơ định danh (biến có thể tái định danh và cách xử lý):** Toàn bộ thông tin định danh trực tiếp (họ tên, số bệnh án gốc, ngày sinh, ngày nhập/xuất viện, địa chỉ) đã bị loại bỏ hoàn toàn, thay bằng mã số thứ tự ngẫu nhiên `ID` ($1$ đến $1.700$). Nhóm chỉ báo cáo số liệu tổng hợp theo nhóm phân tầng (`AGE_GROUP`: $< 50$, $50–65$, $> 65$ tuổi) và tuyệt đối không suy đoán danh tính cá nhân đơn lẻ.

## Phần B. Đánh giá đầy đủ

* **Riêng tư và bảo mật (biện pháp đã thực hiện theo quy định áp dụng):** Tệp dữ liệu gốc và bảng tính Excel chỉ lưu trữ nội bộ phục vụ học phần *Phương pháp thống kê dữ liệu y sinh* tại Đại học Bách khoa Hà Nội và đẩy lên kho GitHub học thuật đúng phạm vi giấy phép mở CC BY 4.0; báo cáo chỉ trình bày bảng thống kê tổng hợp cấp độ nhóm.

* **Công bằng và sai lệch (kết quả theo phân nhóm, giới hạn cỡ mẫu phân nhóm):** Nghiên cứu chủ động phân tầng theo Tuổi, Giới tính và $3$ bệnh nền để tránh che lấp sự chênh lệch nguy cơ giữa các nhóm bệnh nhân. Đồng thời nhận diện rõ sai lệch chọn mẫu lịch sử (1992–1995 tại Nga), giới hạn cỡ mẫu nhỏ ở nhóm $< 50$ tuổi ($n = 221$, $k = 7$) và nhiễu tuổi tác khi so sánh tử vong giữa nữ và nam.

* **An toàn khi triển khai (vai trò hỗ trợ, giám sát của người chuyên môn):** Kết quả nghiên cứu chỉ phục vụ mục đích minh họa phương pháp luận thống kê y sinh, tuyệt đối không sử dụng làm công cụ chẩn đoán hay ra quyết định điều trị lâm sàng trực tiếp trên người bệnh; toàn bộ quá trình được thực hiện dưới sự hướng dẫn của giảng viên bộ môn (TS. Trần Anh Vũ và Th.S Hoàng Quang Huy).

## Tiêu chí đạt

* \[x\] **Phần A hoàn thành trước khi phân tích dữ liệu về người:** Đã xác minh nguồn gốc mở UCI/GigaDB, giấy phép CC BY 4.0 và tình trạng khử định danh `ID` ngay từ bước kiểm toán dữ liệu tuần 6–8 trước khi tiến hành tính toán $95\%\text{ CI}$ và kiểm định giả thuyết.

## Lỗi thường gặp

* **Cho rằng bỏ tên là đã ẩn danh:** *(Đã tránh: ngoài việc xác nhận dữ liệu đã xóa tên/số bệnh án gốc, nhóm còn gộp biến tuổi liên tục `AGE` thành* $3$ *khoảng rộng* $< 50$*,* $50–65$*,* $> 65$ *và chỉ báo cáo thống kê tổng hợp cấp độ nhóm).*

* **Kết luận công bằng từ phân nhóm quá nhỏ:** *(Đã tránh: chỉ rõ độ rộng khoảng tin cậy lớn ở các phân nhóm nhỏ như `< 50 tuổi` [*$n = 221$*,* $k = 7$*] hay `Đái tháo đường` [*$n = 228$*], đồng thời cảnh báo yếu tố gây nhiễu tuổi tác khi so sánh nữ và nam).*