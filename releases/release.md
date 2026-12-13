## Bản phát hành chính thức v1.0.0 — Đồ án Phương pháp thống kê dữ liệu Y Sinh

**Đề tài:** Ước lượng khoảng tin cậy cho tỷ lệ tử vong và phân tầng nguy cơ ở bệnh nhân nhồi máu cơ tim  
**Nhóm thực hiện:** Nhóm 8 — Hoàng Đỗ Uyển Nhi (202414558), Thân Thiên Bảo (202414474)  
**Giảng viên hướng dẫn:** TS. Trần Anh Vũ, Th.S Hoàng Quang Huy (Trường Điện – Điện tử, ĐH Bách khoa Hà Nội)

---

### Tổng quan kết quả chính trong phiên bản `v1.0.0`
- **Tỷ lệ tử vong nội viện chung ($N = 1.700$):** **$15,94\%$** ($271/1.700$ ca), với khoảng tin cậy 95% chuẩn mực theo **Wilson Score là $14,28\% - 17,76\%$** (độ rộng $3,48$ điểm phần trăm).
- **Đối chiếu 3 phương pháp 95% CI:** Khẳng định **Wilson Score** khắc phục triệt để hiện tượng kéo lệch cận dưới của **Wald** ở các phân nhóm biến cố hiếm (như nhóm `< 50 tuổi` với $k = 7$ hoặc `thuyên tắc huyết khối` với $k = 12$).
- **Nguyên nhân tử vong chủ đạo:** **Sốc tim** ($40,6\%$ số ca tử vong) và **Vỡ tim** ($19,9\%$).
- **Phân tầng nguy cơ & Kiểm soát nhiễu:** **Tuổi $> 65$** là yếu tố liên quan mạnh nhất ($\chi^2 = 59,45;\; p < 0,001;\; \text{OR}_{\text{thô}} = 9,61$), tiếp theo là **Đái tháo đường** ($\text{OR} = 1,90$) và **NMCT tái phát** ($\text{OR} = 1,78$). Đã nhận diện tác động gây nhiễu tuổi tác ở biến **Giới tính nữ** ($67,6$ vs. $58,4$ tuổi) và áp dụng ngưỡng hiệu chỉnh đa kiểm định **Bonferroni** ($\alpha = 0,01$).

---

### Danh mục tài liệu & hiện vật đính kèm
- `README.md`: Tổng quan dự án, cấu trúc thư mục và hướng dẫn tái lập quy trình trên Excel.
- `reports/final_report.md` & file `.docx` đính kèm: Báo cáo cuối kỳ hoàn chỉnh (kèm 5 bảng số liệu và 4 biểu đồ vector 300 DPI).
- `reports/CASE_STUDY.md`: Nghiên cứu tình huống giáo dục kèm dữ liệu ẩn danh, câu hỏi thảo luận và mã nguồn mẫu (Python & R).
- `claims/CLAIM_REGISTER.md`: Sổ đăng ký $7$ tuyên bố khoa học (`CLM-01` đến `CLM-07`) liên kết chặt chẽ với bằng chứng thực nghiệm và độ tin cậy.
- `slides/`: Bộ slide bảo vệ cuối kỳ đã chuẩn hóa.
- `data/` & file `.xlsx` đính kèm: Bộ dữ liệu đã làm sạch và toàn bộ công thức Excel (`PivotTable`, `NORM.S.INV`, `BETA.INV`, `CHISQ.TEST`, `CHISQ.INV.RT`).

---

### Nguồn dữ liệu & Giấy phép
- **Dữ liệu gốc:** Golovenkin et al. (2020), *Myocardial Infarction Complications Database* (`doi: 10.1093/gigascience/giaa128` / UCI Repository `doi: 10.25392/leicester.data.12045261.v3`).
- **Giấy phép:** Phân phối phục vụ mục đích học thuật và giáo dục theo chuẩn **CC BY 4.0**.