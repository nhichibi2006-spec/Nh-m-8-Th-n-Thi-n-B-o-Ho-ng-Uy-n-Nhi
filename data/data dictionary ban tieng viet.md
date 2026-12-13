# Từ điển Dữ liệu Song ngữ & Thống kê Mô tả: Bộ dữ liệu Biến chứng Nhồi máu Cơ tim

## 1. Mô tả Tổng quan (General Description)

Bộ dữ liệu **Biến chứng Nhồi máu Cơ tim (Myocardial Infarction Complications Database)** được thu thập tại Bệnh viện Lâm sàng Liên quận Krasnoyarsk số 20 mang tên I. S. Berzon (Nga) trong giai đoạn 1992–1995.

* **Tổng số bản ghi (Records / Patients):** $1.700$
* **Số biến đầu vào (Input features):** $111$
* **Số biến biến chứng / kết cục (Complications):** $12$
* **Tỷ lệ dữ liệu khuyết tổng thể (Missing values):** $7,6\%$

---

## 2. Danh mục 12 Biến Biến chứng / Kết cục (Complications)

| STT | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Số ca mắc (`1`) | Tỷ lệ (%) |
| :---: | :--- | :--- | :---: | :--- | :---: | :---: |
| 2.1 | Atrial fibrillation | Rung nhĩ | `FIBR_PREDS` | Nhị phân | 170 | 10,00% |
| 2.2 | Supraventricular tachycardia | Nhịp nhanh trên thất | `PREDS_TAH` | Nhị phân | 20 | 1,18% |
| 2.3 | Ventricular tachycardia | Nhịp nhanh thất | `JELUD_TAH` | Nhị phân | 42 | 2,47% |
| 2.4 | Ventricular fibrillation | Rung thất | `FIBR_JELUD` | Nhị phân | 71 | 4,18% |
| 2.5 | Third-degree AV block | Block nhĩ thất độ 3 | `A_V_BLOK` | Nhị phân | 57 | 3,35% |
| 2.6 | Pulmonary edema | Phù phổi cấp | `OTEK_LANC` | Nhị phân | 159 | 9,35% |
| 2.7 | Myocardial rupture | Vỡ tim | `RAZRIV` | Nhị phân | 54 | 3,18% |
| 2.8 | Dressler syndrome | Hội chứng Dressler | `DRESSLER` | Nhị phân | 75 | 4,41% |
| 2.9 | Chronic heart failure | Suy tim mạn tính | `ZSN` | Nhị phân | 394 | 23,18% |
| 2.10 | Relapse of the myocardial infarction | Nhồi máu cơ tim tái phát | `REC_IM` | Nhị phân | 159 | 9,35% |
| 2.11 | Post-infarction angina | Đau thắt ngực sau nhồi máu | `P_IM_STEN` | Nhị phân | 148 | 8,71% |
| 2.12 | Lethal outcome (cause) | Kết cục tử vong (và nguyên nhân) | `LET_IS` | Định danh (0–7) | 271 | 15,94% |

### Chi tiết mã hóa biến Kết cục tử vong (`LET_IS` – Lethal outcome)

| Mã | Giá trị tiếng Anh | Giá trị tiếng Việt | Số ca (#Cases) | Tỷ lệ (%) |
| :---: | :--- | :--- | :---: | :---: |
| `0` | Alive | Sống sót | 1429 | 84,06% |
| `1` | Cardiogenic shock | Sốc tim | 110 | 6,47% |
| `2` | Pulmonary edema | Phù phổi cấp | 18 | 1,06% |
| `3` | Myocardial rupture | Vỡ tim | 54 | 3,18% |
| `4` | Progress of congestive heart failure | Tiến triển suy tim sung huyết | 23 | 1,35% |
| `5` | Thromboembolism | Thuyên tắc huyết khối | 12 | 0,71% |
| `6` | Asystole | Vô tâm thu | 27 | 1,59% |
| `7` | Ventricular fibrillation | Rung thất | 27 | 1,59% |

*(Ghi chú: Các biến chứng không loại trừ lẫn nhau. Có $663$ bệnh án không ghi nhận biến chứng nào; tối đa $5$ biến chứng đồng thời trên một bệnh án với $36$ ca có $4$ biến chứng và $7$ ca có $5$ biến chứng).*

---

## 3. Các biến Đầu vào Đo lường tại Thời điểm Nhập viện (101 Biến)

### 3.1 – 3.11 Thông tin Nhân khẩu học & Tiền sử Bệnh Tim mạch

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Thống kê mô tả / Phân bố giá trị | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| 3.1 | Age | Tuổi | `AGE` | Số (Numeric) | Min: $26$; Max: $92$; Mean: $61,86$; STD: $11,26$ | 8 (0,47%) |
| 3.2 | Gender | Giới tính | `SEX` | Nhị phân | `0` (Nữ): $635$ ($37,35\%$); `1` (Nam): $1065$ ($62,65\%$) | 0 (0,00%) |
| 3.3 | Quantity of myocardial infarctions in the anamnesis | Số lần nhồi máu cơ tim trong tiền sử | `INF_ANAM` | Thứ bậc | `0`: $1060$ ($62,35\%$); `1`: $410$ ($24,12\%$); `2`: $147$ ($8,65\%$); `3+`: $79$ ($4,65\%$) | 4 (0,24%) |
| 3.4 | Exertional angina pectoris in the anamnesis | Đau thắt ngực khi gắng sức trong tiền sử (năm) | `STENOK_AN` | Thứ bậc | `0`: $661$ ($38,88\%$); `1`: $146$; `2`: $137$; `3`: $117$; `4`: $76$; `5`: $125$; `6+`: $332$ ($19,53\%$) | 106 (6,24%) |
| 3.5 | Functional class (FC) of angina pectoris in the last year | Phân độ chức năng (FC) đau thắt ngực năm qua | `FK_STENOK` | Thứ bậc | `0` (Không): $661$ ($38,88\%$); `1` (I): $47$; `2` (II): $854$ ($50,24\%$); `3` (III): $54$; `4` (IV): $11$ | 73 (4,29%) |
| 3.6 | Coronary heart disease (CHD) in recent weeks/days before admission | Bệnh mạch vành (CHD) vài tuần/ngày trước nhập viện | `IBS_POST` | Thứ bậc | `0` (Không): $418$ ($24,59\%$); `1` (Gắng sức): $548$ ($32,24\%$); `2` (Không ổn định): $683$ ($40,18\%$) | 51 (3,00%) |
| 3.7 | Heredity on CHD | Tiền sử gia đình mắc bệnh mạch vành | `IBS_NASL` | Nhị phân | `0` (Không): $45$ ($2,65\%$); `1` (Có): $27$ ($1,59\%$) | 1628 (95,76%) |
| 3.8 | Presence of an essential hypertension | Tăng huyết áp nguyên phát | `GB` | Thứ bậc | `0` (Không): $605$ ($35,59\%$); `1` (GĐ 1): $11$; `2` (GĐ 2): $880$ ($51,76\%$); `3` (GĐ 3): $195$ ($11,47\%$) | 9 (0,53%) |
| 3.9 | Symptomatic hypertension | Tăng huyết áp triệu chứng | `SIM_GIPERT` | Nhị phân | `0` (Không): $1635$ ($96,18\%$); `1` (Có): $57$ ($3,35\%$) | 8 (0,47%) |
| 3.10 | Duration of arterial hypertension | Thời gian mắc tăng huyết áp động mạch | `DLIT_AG` | Thứ bậc | `0`: $551$; `1–5` năm: $304$; `6–10` năm: $165$; `>10` năm (`7`): $432$ ($25,41\%$) | 248 (14,59%) |
| 3.11 | Presence of chronic Heart failure (HF) in the anamnesis | Tiền sử suy tim mạn tính | `ZSN_A` | Thứ bậc 1 phần | `0` (Không): $1468$ ($86,35\%$); `1` (GĐ I): $103$; `2` (IIA phải): $27$; `3` (IIA trái): $29$; `4` (IIB): $19$ | 54 (3,18%) |

### 3.12 – 3.32 Tiền sử Rối loạn Nhịp, Block Dẫn truyền & Bệnh Đồng mắc (Nhị phân)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | `0` – Không (# / %) | `1` – Có (# / %) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 3.12 | Observing of arrhythmia in the anamnesis | Có ghi nhận rối loạn nhịp tim trong tiền sử | `nr11` | 1637 (96,29%) | 42 (2,47%) | 21 (1,24%) |
| 3.13 | Premature atrial contractions in the anamnesis | Ngoại tâm thu nhĩ trong tiền sử | `nr01` | 1675 (98,53%) | 4 (0,24%) | 21 (1,24%) |
| 3.14 | Premature ventricular contractions in the anamnesis | Ngoại tâm thu thất trong tiền sử | `nr02` | 1660 (97,65%) | 19 (1,12%) | 21 (1,24%) |
| 3.15 | Paroxysms of atrial fibrillation in the anamnesis | Rung nhĩ kịch phát trong tiền sử | `nr03` | 1644 (96,71%) | 35 (2,06%) | 21 (1,24%) |
| 3.16 | A persistent form of atrial fibrillation in the anamnesis | Rung nhĩ dai dẳng trong tiền sử | `nr04` | 1650 (97,06%) | 29 (1,71%) | 21 (1,24%) |
| 3.17 | Ventricular fibrillation in the anamnesis | Rung thất trong tiền sử | `nr07` | 1678 (98,71%) | 1 (0,06%) | 21 (1,24%) |
| 3.18 | Ventricular paroxysmal tachycardia in the anamnesis | Nhịp nhanh thất kịch phát trong tiền sử | `nr08` | 1675 (98,53%) | 4 (0,24%) | 21 (1,24%) |
| 3.19 | First-degree AV block in the anamnesis | Block nhĩ thất độ 1 trong tiền sử | `np01` | 1680 (98,82%) | 2 (0,12%) | 18 (1,06%) |
| 3.20 | Third-degree AV block in the anamnesis | Block nhĩ thất độ 3 trong tiền sử | `np04` | 1679 (98,76%) | 3 (0,18%) | 18 (1,06%) |
| 3.21 | LBBB (anterior branch) in the anamnesis | Block phân nhánh trái trước (LBBB) trong tiền sử | `np05` | 1671 (98,29%) | 11 (0,65%) | 18 (1,06%) |
| 3.22 | Incomplete LBBB in the anamnesis | Block nhánh trái không hoàn toàn trong tiền sử | `np07` | 1681 (98,88%) | 1 (0,06%) | 18 (1,06%) |
| 3.23 | Complete LBBB in the anamnesis | Block nhánh trái hoàn toàn trong tiền sử | `np08` | 1676 (98,59%) | 6 (0,35%) | 18 (1,06%) |
| 3.24 | Incomplete RBBB in the anamnesis | Block nhánh phải không hoàn toàn trong tiền sử | `np09` | 1680 (98,82%) | 2 (0,12%) | 18 (1,06%) |
| 3.25 | Complete RBBB in the anamnesis | Block nhánh phải hoàn toàn trong tiền sử | `np10` | 1679 (98,76%) | 3 (0,18%) | 18 (1,06%) |
| 3.26 | Diabetes mellitus in the anamnesis | Đái tháo đường trong tiền sử | `endocr_01` | 1461 (85,94%) | 228 (13,41%) | 11 (0,65%) |
| 3.27 | Obesity in the anamnesis | Béo phì trong tiền sử | `endocr_02` | 1648 (96,94%) | 42 (2,47%) | 10 (0,59%) |
| 3.28 | Thyrotoxicosis in the anamnesis | Nhiễm độc giáp trong tiền sử | `endocr_03` | 1677 (98,65%) | 13 (0,76%) | 10 (0,59%) |
| 3.29 | Chronic bronchitis in the anamnesis | Viêm phế quản mạn tính trong tiền sử | `zab_leg_01` | 1559 (91,71%) | 134 (7,88%) | 7 (0,41%) |
| 3.30 | Obstructive chronic bronchitis in the anamnesis | Viêm phế quản mạn tính tắc nghẽn trong tiền sử | `zab_leg_02` | 1572 (92,47%) | 121 (7,12%) | 7 (0,41%) |
| 3.31 | Bronchial asthma in the anamnesis | Hen phế quản trong tiền sử | `zab_leg_03` | 1656 (97,41%) | 37 (2,18%) | 7 (0,41%) |
| 3.32 | Pulmonary tuberculosis in the anamnesis | Lao phổi trong tiền sử | `zab_leg_06` | 1684 (99,06%) | 9 (0,53%) | 7 (0,41%) |

### 3.33 – 3.36 Chỉ số Huyết áp lúc Nhập viện (Thuộc tính số)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Min | Max | Trung bình | STD | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 3.33 | Systolic blood pressure according to Emergency Cardiology Team | Huyết áp tâm thu theo Đội Cấp cứu Tim mạch | `S_AD_KBRIG` | 0 | 260 | 136,91 | 34,97 | 1076 (63,29%) |
| 3.34 | Diastolic blood pressure according to Emergency Cardiology Team | Huyết áp tâm trương theo Đội Cấp cứu Tim mạch | `D_AD_KBRIG` | 0 | 190 | 81,39 | 19,73 | 1076 (63,29%) |
| 3.35 | Systolic blood pressure according to intensive care unit | Huyết áp tâm thu tại Khoa Hồi sức Tích cực (ICU) | `S_AD_ORIT` | 0 | 260 | 134,59 | 31,34 | 267 (15,71%) |
| 3.36 | Diastolic blood pressure according to intensive care unit | Huyết áp tâm trương tại Khoa Hồi sức Tích cực (ICU) | `D_AD_ORIT` | 0 | 190 | 82,75 | 18,31 | 267 (15,71%) |

### 3.37 – 3.42 Biến cố Lâm sàng tại Thời điểm Nhập ICU / Tiền viện (Nhị phân)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | `0` – Không (# / %) | `1` – Có (# / %) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 3.37 | Pulmonary edema at the time of admission to ICU | Phù phổi cấp tại thời điểm nhập ICU | `O_L_POST` | 1578 (92,82%) | 110 (6,47%) | 12 (0,71%) |
| 3.38 | Cardiogenic shock at the time of admission to ICU | Sốc tim tại thời điểm nhập ICU | `K_SH_POST` | 1639 (96,41%) | 46 (2,71%) | 15 (0,88%) |
| 3.39 | Paroxysms of atrial fibrillation at admission to ICU (or pre-hospital) | Cơn rung nhĩ kịch phát lúc nhập ICU (hoặc tiền viện) | `MP_TP_POST` | 1572 (92,47%) | 114 (6,71%) | 14 (0,82%) |
| 3.40 | Paroxysms of supraventricular tachycardia at admission to ICU | Cơn nhịp nhanh trên thất lúc nhập ICU (hoặc tiền viện) | `SVT_POST` | 1680 (98,82%) | 8 (0,47%) | 12 (0,71%) |
| 3.41 | Paroxysms of ventricular tachycardia at admission to ICU | Cơn nhịp nhanh thất lúc nhập ICU (hoặc tiền viện) | `GT_POST` | 1680 (98,82%) | 8 (0,47%) | 12 (0,71%) |
| 3.42 | Ventricular fibrillation at admission to ICU (or pre-hospital) | Rung thất lúc nhập ICU (hoặc tiền viện) | `FIB_G_POST` | 1673 (98,41%) | 15 (0,88%) | 12 (0,71%) |

### 3.43 – 3.47 Vị trí Nhồi máu Cơ tim trên Điện tâm đồ (ECG)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Phân bố giá trị (`0`: Không nhồi máu; `1–4`: Mức độ biến đổi QRS) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| 3.43 | Presence of an anterior myocardial infarction (LV, leads $V_1–V_4$) | Nhồi máu cơ tim thành trước (thất trái, $V_1–V_4$) | `ant_im` | Thứ bậc | `0`: $660$ ($38,82\%$); `1`: $392$; `2`: $39$; `3`: $34$; `4`: $492$ ($28,94\%$) | 83 (4,88%) |
| 3.44 | Presence of a lateral myocardial infarction (LV, $V_5–V_6$, I, aVL) | Nhồi máu cơ tim thành bên (thất trái, $V_5–V_6$, I, aVL) | `lat_im` | Thứ bậc | `0`: $576$ ($33,88\%$); `1`: $838$ ($49,29\%$); `2`: $97$; `3`: $72$; `4`: $37$ | 80 (4,71%) |
| 3.45 | Presence of an inferior myocardial infarction (LV, III, aVF, II) | Nhồi máu cơ tim thành dưới (thất trái, III, aVF, II) | `inf_im` | Thứ bậc | `0`: $937$ ($55,12\%$); `1`: $195$; `2`: $191$; `3`: $121$; `4`: $176$ ($10,35\%$) | 80 (4,71%) |
| 3.46 | Presence of a posterior myocardial infarction (LV, $V_7–V_9$) | Nhồi máu cơ tim thành sau (thất trái, $V_7–V_9$) | `post_im` | Thứ bậc | `0`: $1370$ ($80,59\%$); `1`: $157$; `2`: $52$; `3`: $35$; `4`: $14$ | 72 (4,24%) |
| 3.47 | Presence of a right ventricular myocardial infarction | Nhồi máu cơ tim thất phải | `IM_PG_P` | Nhị phân | `0` (Không): $1649$ ($97,00\%$); `1` (Có): $50$ ($2,94\%$) | 1 (0,06%) |

### 3.48 – 3.73 Nhịp tim & Rối loạn Dẫn truyền trên ECG lúc Nhập viện (Nhị phân)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | `0` – Không (# / %) | `1` – Có (# / %) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 3.48 | ECG rhythm at admission – sinus (heart rate 60–90) | Nhịp xoang bình thường lúc nhập viện ($60–90$ ck/phút) | `ritm_ecg_p_01` | 519 (30,53%) | 1029 (60,53%) | 152 (8,94%) |
| 3.49 | ECG rhythm at admission – atrial fibrillation | Nhịp rung nhĩ lúc nhập viện | `ritm_ecg_p_02` | 1453 (85,47%) | 95 (5,59%) | 152 (8,94%) |
| 3.50 | ECG rhythm at admission – atrial | Nhịp nhĩ lúc nhập viện | `ritm_ecg_p_04` | 1525 (89,71%) | 23 (1,35%) | 152 (8,94%) |
| 3.51 | ECG rhythm at admission – idioventricular | Nhịp tự thất lúc nhập viện | `ritm_ecg_p_06` | 1547 (91,00%) | 1 (0,06%) | 152 (8,94%) |
| 3.52 | ECG rhythm at admission – sinus tachycardia (HR > 90) | Nhịp nhanh xoang lúc nhập viện ($> 90$ ck/phút) | `ritm_ecg_p_07` | 1195 (70,29%) | 353 (20,76%) | 152 (8,94%) |
| 3.53 | ECG rhythm at admission – sinus bradycardia (HR < 60) | Nhịp chậm xoang lúc nhập viện ($< 60$ ck/phút) | `ritm_ecg_p_08` | 1502 (88,35%) | 46 (2,71%) | 152 (8,94%) |
| 3.54 | Premature atrial contractions on ECG at admission | Ngoại tâm thu nhĩ trên ECG lúc nhập viện | `n_r_ecg_p_01` | 1527 (89,82%) | 58 (3,41%) | 115 (6,76%) |
| 3.55 | Frequent premature atrial contractions on ECG at admission | Ngoại tâm thu nhĩ dày trên ECG lúc nhập viện | `n_r_ecg_p_02` | 1577 (92,76%) | 8 (0,47%) | 115 (6,76%) |
| 3.56 | Premature ventricular contractions on ECG at admission | Ngoại tâm thu thất trên ECG lúc nhập viện | `n_r_ecg_p_03` | 1381 (81,24%) | 204 (12,00%) | 115 (6,76%) |
| 3.57 | Frequent premature ventricular contractions on ECG at admission | Ngoại tâm thu thất dày trên ECG lúc nhập viện | `n_r_ecg_p_04` | 1516 (89,18%) | 69 (4,06%) | 115 (6,76%) |
| 3.58 | Paroxysms of atrial fibrillation on ECG at admission | Cơn rung nhĩ kịch phát trên ECG lúc nhập viện | `n_r_ecg_p_05` | 1515 (89,12%) | 70 (4,12%) | 115 (6,76%) |
| 3.59 | Persistent form of atrial fibrillation on ECG at admission | Rung nhĩ dai dẳng trên ECG lúc nhập viện | `n_r_ecg_p_06` | 1553 (91,35%) | 32 (1,88%) | 115 (6,76%) |
| 3.60 | Paroxysms of supraventricular tachycardia on ECG at admission | Cơn nhịp nhanh trên thất kịch phát trên ECG | `n_r_ecg_p_08` | 1581 (93,00%) | 4 (0,24%) | 115 (6,76%) |
| 3.61 | Paroxysms of ventricular tachycardia on ECG at admission | Cơn nhịp nhanh thất kịch phát trên ECG | `n_r_ecg_p_09` | 1583 (93,12%) | 2 (0,12%) | 115 (6,76%) |
| 3.62 | Ventricular fibrillation on ECG at admission | Rung thất trên ECG lúc nhập viện | `n_r_ecg_p_10` | 1583 (93,12%) | 2 (0,12%) | 115 (6,76%) |
| 3.63 | Sinoatrial block on ECG at admission | Block xoang nhĩ trên ECG lúc nhập viện | `n_p_ecg_p_01` | 1583 (93,12%) | 2 (0,12%) | 115 (6,76%) |
| 3.64 | First-degree AV block on ECG at admission | Block nhĩ thất độ 1 trên ECG lúc nhập viện | `n_p_ecg_p_03` | 1553 (91,35%) | 32 (1,88%) | 115 (6,76%) |
| 3.65 | Type 1 Second-degree AV block (Mobitz I/Wenckebach) on ECG | Block nhĩ thất độ 2 type 1 (Mobitz I) trên ECG | `n_p_ecg_p_04` | 1580 (92,94%) | 5 (0,29%) | 115 (6,76%) |
| 3.66 | Type 2 Second-degree AV block (Mobitz II/Hay) on ECG | Block nhĩ thất độ 2 type 2 (Mobitz II) trên ECG | `n_p_ecg_p_05` | 1583 (93,12%) | 2 (0,12%) | 115 (6,76%) |
| 3.67 | Third-degree AV block on ECG at admission | Block nhĩ thất độ 3 trên ECG lúc nhập viện | `n_p_ecg_p_06` | 1558 (91,65%) | 27 (1,59%) | 115 (6,76%) |
| 3.68 | LBBB (anterior branch) on ECG at admission | Block phân nhánh trái trước (LBBB) trên ECG | `n_p_ecg_p_07` | 1483 (87,24%) | 102 (6,00%) | 115 (6,76%) |
| 3.69 | LBBB (posterior branch) on ECG at admission | Block phân nhánh trái sau (LBBB) trên ECG | `n_p_ecg_p_08` | 1578 (92,82%) | 7 (0,41%) | 115 (6,76%) |
| 3.70 | Incomplete LBBB on ECG at admission | Block nhánh trái không hoàn toàn trên ECG | `n_p_ecg_p_09` | 1575 (92,65%) | 10 (0,59%) | 115 (6,76%) |
| 3.71 | Complete LBBB on ECG at admission | Block nhánh trái hoàn toàn trên ECG | `n_p_ecg_p_10` | 1551 (91,24%) | 34 (2,00%) | 115 (6,76%) |
| 3.72 | Incomplete RBBB on ECG at admission | Block nhánh phải không hoàn toàn trên ECG | `n_p_ecg_p_11` | 1557 (91,59%) | 28 (1,65%) | 115 (6,76%) |
| 3.73 | Complete RBBB on ECG at admission | Block nhánh phải hoàn toàn trên ECG | `n_p_ecg_p_12` | 1507 (88,65%) | 78 (4,59%) | 115 (6,76%) |

### 3.74 – 3.80 Điều trị Tiêu sợi huyết (Nhị phân)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | `0` – Không (# / %) | `1` – Có (# / %) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 3.74 | Fibrinolytic therapy by Celiasum 750k IU | Tiêu sợi huyết bằng Celiasum 750.000 IU | `fibr_ter_01` | 1677 (98,65%) | 13 (0,76%) | 10 (0,59%) |
| 3.75 | Fibrinolytic therapy by Celiasum 1m IU | Tiêu sợi huyết bằng Celiasum 1 triệu IU | `fibr_ter_02` | 1674 (98,47%) | 16 (0,94%) | 10 (0,59%) |
| 3.76 | Fibrinolytic therapy by Celiasum 3m IU | Tiêu sợi huyết bằng Celiasum 3 triệu IU | `fibr_ter_03` | 1622 (95,41%) | 68 (4,00%) | 10 (0,59%) |
| 3.77 | Fibrinolytic therapy by Streptase | Tiêu sợi huyết bằng Streptase | `fibr_ter_05` | 1686 (99,18%) | 4 (0,24%) | 10 (0,59%) |
| 3.78 | Fibrinolytic therapy by Celiasum 500k IU | Tiêu sợi huyết bằng Celiasum 500.000 IU | `fibr_ter_06` | 1681 (98,88%) | 9 (0,53%) | 10 (0,59%) |
| 3.79 | Fibrinolytic therapy by Celiasum 250k IU | Tiêu sợi huyết bằng Celiasum 250.000 IU | `fibr_ter_07` | 1684 (99,06%) | 6 (0,35%) | 10 (0,59%) |
| 3.80 | Fibrinolytic therapy by Streptodecase 1.5m IU | Tiêu sợi huyết bằng Streptodecase 1,5 triệu IU | `fibr_ter_08` | 1688 (99,29%) | 2 (0,12%) | 10 (0,59%) |

### 3.81 – 3.89 Chỉ số Xét nghiệm Sinh hóa & Huyết học

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Thống kê mô tả / Phân bố giá trị | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| 3.81 | Hypokalemia ($< 4 \text{ mmol/L}$) | Hạ kali máu ($< 4 \text{ mmol/L}$) | `GIPO_K` | Nhị phân | `0` (Không): $797$ ($46,88\%$); `1` (Có): $534$ ($31,41\%$) | 369 (21,71%) |
| 3.82 | Serum potassium content ($\text{mmol/L}$) | Nồng độ kali huyết thanh ($\text{mmol/L}$) | `K_BLOOD` | Số (Numeric) | Min: $2,3$; Max: $8,2$; Mean: $4,19$; STD: $0,75$ | 371 (21,82%) |
| 3.83 | Increase of sodium in serum ($> 150 \text{ mmol/L}$) | Tăng natri huyết thanh ($> 150 \text{ mmol/L}$) | `GIPER_Na` | Nhị phân | `0` (Không): $1295$ ($76,18\%$); `1` (Có): $30$ ($1,76\%$) | 375 (22,06%) |
| 3.84 | Serum sodium content ($\text{mmol/L}$) | Nồng độ natri huyết thanh ($\text{mmol/L}$) | `Na_BLOOD` | Số (Numeric) | Min: $117$; Max: $169$; Mean: $136,55$; STD: $6,51$ | 375 (22,06%) |
| 3.85 | Serum AlAT content ($\text{IU/L}$) | Hoạt độ men gan AlAT huyết thanh ($\text{IU/L}$) | `ALT_BLOOD` | Số (Numeric) | Min: $0,03$; Max: $3,00$; Mean: $0,48$; STD: $0,39$ | 284 (16,71%) |
| 3.86 | Serum AsAT content ($\text{IU/L}$) | Hoạt độ men gan AsAT huyết thanh ($\text{IU/L}$) | `AST_BLOOD` | Số (Numeric) | Min: $0,04$; Max: $2,15$; Mean: $0,26$; STD: $0,20$ | 285 (16,67%) |
| 3.87 | Serum CPK content ($\text{IU/L}$) | Nồng độ CPK huyết thanh ($\text{IU/L}$) | `KFK_BLOOD` | Số (Numeric) | Min: $1,2$; Max: $3,6$; Mean: $2,00$; STD: $0,95$ | 1696 (99,76%) |
| 3.88 | White blood cell count (billions per liter) | Số lượng bạch cầu ($\times 10^9/\text{L}$) | `L_BLOOD` | Số (Numeric) | Min: $2,0$; Max: $27,9$; Mean: $8,78$; STD: $3,40$ | 125 (7,35%) |
| 3.89 | ESR (Erythrocyte sedimentation rate) ($\text{mm}$) | Tốc độ máu lắng – ESR ($\text{mm}$) | `ROE` | Số (Numeric) | Min: $1$; Max: $140$; Mean: $13,44$; STD: $11,29$ | 203 (19,94%) |

### 3.90 – 3.101 Thời gian Nhập viện & Thuốc Sử dụng Tiền viện / tại ICU

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Thống kê mô tả / Phân bố giá trị | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| 3.90 | Time elapsed from the beginning of the attack of CHD to hospital | Thời gian từ lúc khởi phát cơn đau đến khi nhập viện | `TIME_B_S` | Thứ bậc (1–9) | `1` ($<2\text{h}$): $198$; `2` ($2–4\text{h}$): $360$; `3` ($4–6\text{h}$): $175$; `4–6` ($6–24\text{h}$): $330$; `7–9` ($>1$ ngày): $511$ | 126 (7,41%) |
| 3.91 | Use of opioid drugs by the Emergency Cardiology Team | Dùng thuốc giảm đau opioid bởi Đội Cấp cứu | `NA_KB` | Nhị phân | `0` (Không): $425$ ($25,00\%$); `1` (Có): $618$ ($36,35\%$) | 657 (38,65%) |
| 3.92 | Use of NSAIDs by the Emergency Cardiology Team | Dùng thuốc kháng viêm NSAIDs bởi Đội Cấp cứu | `NOT_NA_KB` | Nhị phân | `0`: $313$ ($18,41\%$); `1`: $700$ ($41,18\%$); Giá trị lạ `2??`: $1$ ($0,06\%$) | 375 (22,06%) |
| 3.93 | Use of lidocaine by the Emergency Cardiology Team | Dùng lidocaine bởi Đội Cấp cứu | `LID_KB` | Nhị phân | `0` (Không): $627$ ($36,88\%$); `1` (Có): $396$ ($23,29\%$) | 677 (39,82%) |
| 3.94 | Use of liquid nitrates in the ICU | Dùng nitrat đường tĩnh mạch/lỏng tại ICU | `NITR_S` | Nhị phân | `0`: $1496$ ($88,00\%$); `1`: $194$ ($11,41\%$); Giá trị lạ `10`: $1$ ($0,06\%$) | 9 (0,53%) |
| 3.95 | Use of lidocaine in the ICU | Dùng lidocaine tại ICU | `LID_S_n` | Nhị phân | `0` (Không): $1211$ ($71,24\%$); `1` (Có): $479$ ($28,18\%$) | 10 (0,59%) |
| 3.96 | Use of beta-blockers in the ICU | Dùng thuốc chẹn beta tại ICU | `B_BLOK_S_n` | Nhị phân | `0` (Không): $1474$ ($86,71\%$); `1` (Có): $215$ ($12,65\%$) | 11 (0,65%) |
| 3.97 | Use of calcium channel blockers in the ICU | Dùng thuốc chẹn kênh canxi tại ICU | `ANT_CA_S_n` | Nhị phân | `0` (Không): $562$ ($33,06\%$); `1` (Có): $1125$ ($66,18\%$) | 13 (0,76%) |
| 3.98 | Use of anticoagulants (heparin) in the ICU | Dùng thuốc chống đông (heparin) tại ICU | `GEPAR_S_n` | Nhị phân | `0` (Không): $480$ ($28,24\%$); `1` (Có): $1203$ ($70,76\%$) | 17 (1,00%) |
| 3.99 | Use of acetylsalicylic acid in the ICU | Dùng axit acetylsalicylic (aspirin) tại ICU | `ASP_S_n` | Nhị phân | `0` (Không): $431$ ($25,35\%$); `1` (Có): $1252$ ($73,65\%$) | 17 (1,00%) |
| 3.100 | Use of Ticlid in the ICU | Dùng Ticlid tại ICU | `TIKL_S_n` | Nhị phân | `0` (Không): $1654$ ($97,29\%$); `1` (Có): $30$ ($1,76\%$) | 16 (0,94%) |
| 3.101 | Use of Trental in the ICU | Dùng Trental tại ICU | `TRENT_S_n` | Nhị phân | `0` (Không): $1343$ ($79,00\%$); `1` (Có): $341$ ($20,06\%$) | 16 (0,94%) |

---

## 4. Các biến Theo dõi Diễn biến Nội viện (Ngày 1, Ngày 2, Ngày 3 – 9 Biến)

| Mục | Tên tiếng Anh (English Name) | Tên tiếng Việt (Vietnamese Name) | Ký hiệu biến | Kiểu dữ liệu | Phân bố giá trị (`0`: Không; `1`: 1 lần; `2`: 2 lần; `3`: 3 lần; `4`: 4 lần) | Khuyết (# / %) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| **Ngày 1** | **Đo lường trước kết thúc 24 giờ sau nhập viện** | | | | | |
| 4.1 | Relapse of the pain in the first hours of the hospital period | Tái phát cơn đau trong những giờ đầu nhập viện | `R_AB_1_n` | Thứ bậc | `0`: $1282$ ($75,41\%$); `1`: $298$; `2`: $78$; `3+`: $26$ | 16 (0,94%) |
| 4.2 | Use of opioid drugs in the ICU in the first hours | Dùng thuốc giảm đau opioid tại ICU trong những giờ đầu | `NA_R_1_n` | Thứ bậc | `0`: $1108$ ($65,18\%$); `1`: $409$; `2`: $132$; `3`: $35$; `4`: $11$ | 5 (0,29%) |
| 4.3 | Use of NSAIDs in the ICU in the first hours | Dùng thuốc NSAIDs tại ICU trong những giờ đầu | `NOT_NA_1_n` | Thứ bậc | `0`: $1237$ ($72,76\%$); `1`: $376$; `2`: $53$; `3`: $17$; `4+`: $7$ | 10 (0,59%) |
| **Ngày 2** | **Đo lường trước kết thúc 48 giờ sau nhập viện** | | | | | |
| 5.1 | Relapse of the pain in the second day of the hospital period | Tái phát cơn đau trong ngày thứ hai nằm viện | `R_AB_2_n` | Thứ bậc | `0`: $1414$ ($83,18\%$); `1`: $133$; `2`: $44$; `3+`: $1$ | 108 (6,35%) |
| 5.2 | Use of opioid drugs in the ICU in the second day | Dùng thuốc giảm đau opioid tại ICU trong ngày thứ hai | `NA_R_2_n` | Thứ bậc | `0`: $1474$ ($86,71\%$); `1`: $87$; `2`: $30$; `3`: $1$ | 108 (6,35%) |
| 5.3 | Use of NSAIDs in the ICU in the second day | Dùng thuốc NSAIDs tại ICU trong ngày thứ hai | `NOT_NA_2_n` | Thứ bậc | `0`: $1454$ ($85,53\%$); `1`: $95$; `2`: $38$; `3`: $3$ | 110 (6,47%) |
| **Ngày 3** | **Đo lường trước kết thúc 72 giờ sau nhập viện** | | | | | |
| 6.1 | Relapse of the pain in the third day of the hospital period | Tái phát cơn đau trong ngày thứ ba nằm viện | `R_AB_3_n` | Thứ bậc | `0`: $1469$ ($86,41\%$); `1`: $86$; `2`: $15$; `3+`: $2$ | 128 *(gốc in 1469)* |
| 6.2 | Use of opioid drugs in the ICU in the third day | Dùng thuốc giảm đau opioid tại ICU trong ngày thứ ba | `NA_R_3_n` | Thứ bậc | `0`: $1493$ ($87,82\%$); `1`: $60$; `2`: $16$ | 131 (7,71%) |
| 6.3 | Use of NSAIDs in the ICU in the third day | Dùng thuốc NSAIDs tại ICU trong ngày thứ ba | `NOT_NA_3_n` | Thứ bậc | `0`: $1474$ ($86,71\%$); `1`: $57$; `2`: $38$ | 131 (7,71%) |