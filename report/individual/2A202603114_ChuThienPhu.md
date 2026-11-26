# Báo cáo Day 13 — Chu Thiên Phú, 2A202603114

> **Cách dùng mẫu này:** đổi tên file thành `<MSSV>_<HoTen>.md` (họ tên không dấu, viết liền), ví dụ `2A202600123_NguyenVanAn.md`. Đổi tên, đừng chép thành file thứ hai.
>
> Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
- Mã số `2A202603114`, task `D13-2A202603114` (CVAT trên máy, task #62, job #61). 10 frame: s01f22, s01f44, s02f06, s02f41, s03f13, s03f52, s04f35, s04f50, s05f07, s05f43.
- Windows 11 Home; trình duyệt: edge. CVAT Server/UI 2.84.0 trên máy (nâng cấp ngày 26/11/2026). `cvat-sdk` 2.83.0. MSSV bạn ngồi cạnh: 2A202603243.

Tổng cộng 116 cuboid trên 10 frame (Car 85, Cyclist 10, Truck 9, Bus 8, Pedestrian 4). Frame ít nhất là s02f41 với 5 cuboid: cả 5 đều là xe con ở 23,5–37,9 m, frame này không có vật nào được vẽ trong 23 m quanh xe. Nhiều nhất là s05f43 với 23 cuboid. Sau khi sửa, `selfcheck` cờ 22/116 cuboid: 10 cuboid có kích thước ngoài khoảng của class, 13 cuboid có nhiều điểm sát ngay ngoài mép (một cuboid có cả hai). Không còn cờ đáy lơ lửng, đáy chìm hay length < width. Bản đầu có 34 cuboid bị cờ. Phần tôi tin nhất là đáy: chỉ 1/107 cuboid có `ground_gap_m` lệch quá 0,3 m. Phần yếu nhất là hướng: bản đầu không có cuboid nào có `yaw_deg` từ 180° trở lên, tức mọi xe chạy cùng chiều (−y) đều bị ngược đầu. Tôi đã sửa 84 cuboid (mục 5); hướng của khoảng 20 xe đứng yên ở bên trái vẫn chưa chắc (mục 6c). Kích thước xe ở xa cũng còn yếu.

Cách dùng CVAT:
- Góc nhìn: trong khung 3D (Perspective), kéo chuột trái để xoay, kéo chuột phải để dời, lăn con lăn để phóng to; nháy đúp chỗ trống để về góc nhìn mặc định; khung **Top** là ảnh nhìn từ trên xuống.
- Vẽ cuboid: thanh công cụ trái → nút cuboid → chọn label → **Shape**, đưa hộp tới cụm điểm rồi **nháy đúp** để đặt (`Esc` huỷ, `N` vẽ tiếp); chỉnh vị trí và kích thước trong **Top / Side / Front**.
- Hướng: **Appearance → Cuboid orientation**, kéo chấm xanh trong **Top** để vạch đỏ ngắn (`+X`) nằm dọc thân xe và chỉ về đầu xe; xem cuboid trên 7 ảnh camera bằng `python scripts/lab.py preview` (ảnh trong `work/xem/`).

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-<frame>-3d`, `t1-<frame>-top` (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f22 | Phía trước là −y, hướng cam01 nhìn tới, ở cạnh trên của ảnh `t1-s01f22-top`; +x sang trái xe, +y ra sau xe | Gần như phẳng: mặt đường ở z ≈ −1,73 m (5–15 m phía trước), −1,67 m (25–35 m phía trước), −1,76 m và −1,82 m (5–15 m, 25–35 m phía sau); thấp hơn LiDAR khoảng 1,7 m | ~37 m trong phạm vi 50 m (xe con phía sau, s01f22#9); xa nhất có vẽ là 59 m (#11, ngoài phạm vi chấm) | Xe con (9), xe buýt (1), xe hai bánh có người (1) | Xe buýt sát bên trái khoảng 7 m (#7), xe con bên trái 3,4 m (#6), xe con sau-phải 6,7 m (#1), xe con phía sau 20 m (#3) | Một số điểm có thể là người đi xe hai bánh hoặc người đi bộ nhưng không rõ hình dạng; chưa xác nhận được nếu không đối chiếu ảnh camera |
| s01f44 | Như s01f22: phía trước là −y (hướng cam01), +x sang trái, +y ra sau; phía trước ở cạnh trên của ảnh `t1-s01f44-top` | Phẳng, hơi thấp dần ra xa: z ≈ −1,76 m và −1,81 m phía trước, −1,80 m và −1,88 m phía sau; thấp hơn LiDAR khoảng 1,8 m | ~34 m (xe tải và xe con phía trước, #7, #8) | Xe con (7), xe tải (1), người đi bộ (2) | Xe con phía sau 13 m (#4) và 26 m (#6), người đi bộ sau-phải 26 m (#9), xe con trước-trái 6,8 m (#1) | Như s01f22: vài cụm điểm nhỏ có thể là người đi xe hai bánh hoặc người đi bộ, không đủ rõ để xác nhận chỉ bằng point cloud |

Chỉ camera cho biết: màu xe và chữ trên thân xe (phân biệt xe buýt, xe tải, xe con); đèn pha và đèn hậu (nhận ra đầu hay đuôi xe khi xe đứng yên); đèn tín hiệu và vạch kẻ đường. Chỉ LiDAR cho biết: khoảng cách và kích thước bằng mét (xe buýt s01f22#7 cách 7,0 m); vật ở phía sau và trong góc mù giữa các camera (xe con s01f22#3 ở 20 m phía sau, không có trong cam01); độ cao mặt đường quanh xe (khoảng −1,7 đến −1,8 m).

Tám frame lướt (phía trước luôn là −y, hướng cam01; ghi chú chuyển động lấy từ so sánh với frame liền trước và liền sau, cách 1 s):

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f06 | −y (hướng cam01) | Nhiều xe con chạy ngang (yaw gần 0°) ở 31–40 m hai bên: có thể là ngã tư phía trước |
| s02f41 | −y (hướng cam01) | Không có vật nào được vẽ trong 23 m; dòng xe cùng chiều chạy 11–15 m/s |
| s03f13 | −y (hướng cam01) | Tắc đường: các xe ở làn mình và làn bên trái gần như đứng yên, xe mình chỉ nhích 2–4 m/s |
| s03f52 | −y (hướng cam01) | Xe thu dữ liệu đứng yên; xe hai bánh bên phải và xe buýt xa phía sau vẫn chạy |
| s04f35 | −y (hướng cam01) | Xe đang vào cua nhẹ (xoay khoảng 2–3° mỗi giây) |
| s04f50 | −y (hướng cam01) | Hai xe con sát nhau bên phải 7–8 m (#1, #2), `selfcheck` báo nhiều điểm sát mép |
| s05f07 | −y (hướng cam01) | Dòng xe ngược chiều rõ ở bên trái, x ≈ 9–15 m; xe tải phía sau 15 m (#2) |
| s05f43 | −y (hướng cam01) | Xe mình chạy nhanh (~16 m/s); nhiều xe đứng yên ở ~40 m hai bên, có thể là ngã tư |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f22, 6 | Car | Có, sau khi sửa: yaw 270° (từ 0°), mũi tên về −y theo dòng xe cùng chiều | Có: z đáy −1,655 m, `ground_gap_m` 0,08 m | Ảnh `t2-a-car` đúng hộp này | Không: dài 4,55 m đạt, rộng 2,33 m vượt khoảng 1,70–2,10 m |
| (b) xe buýt hoặc xe tải | s01f22, 7 | Bus | Có, sau khi sửa: bản đầu có mũi tên nằm ngang thân xe (yaw 0°, dài 3,15 m < rộng 12,73 m); ảnh camera cho thấy đầu xe quay về phía trước, nên đã xoay thành yaw 270° và đổi dài, rộng | Có: z đáy −1,809 m, `ground_gap_m` −0,04 m | Ảnh `t2-b-bus-truck` đúng hộp này | Một phần: cao 3,36 m đạt; dài 12,73 m hơi vượt 12,5 m; rộng 3,15 m vượt 2,50–2,60 m |
| (c) người đi bộ hoặc xe hai bánh | s01f22, 5 | Cyclist | Chưa chắc: xe đứng yên, yaw 42,2° | Có: z đáy −1,641 m, `ground_gap_m` 0,04 m | Ảnh `t2-c-ped-cyclist` đúng hộp này | Không: 1,66 × 0,50 × 1,45 m, cao dưới khoảng xe đạp có người (1,60–1,90 m) |

Vòng hiệu chuẩn: cuboid của tôi không lệch nhiều so với các bạn, do chúng tôi làm việc chung. Vật bỏ qua vì không đủ cơ sở: không có.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s01f44 / `t4-1-bong-che.png` / frame của tôi | Xe con phía trước chắn tia LiDAR, nên tia không tới được vùng phía sau nó (giả thuyết) | Sau xe con #3 (ngay phía trước, 10,4 m) là một hình quạt rộng khoảng 12° rất thưa điểm: 437 điểm, trong khi hai hình quạt cùng độ rộng hai bên có 1050 và 827 điểm. Sau xe con #2 (trước-trái, 9,0 m): 540 điểm, so với 1179 và 1764. Xe tải #7 ở 34 m nằm trong bóng của #3, nên đã bật occluded cho #7 | Bật occluded cho vật bị che; cuboid bao cả phần suy luận được. Vùng trống sau vật che là chưa quan sát được, không phải đường trống |
| 2. Thưa ở xa | s01f44 / `t4-2-thua-o-xa.png` / frame của tôi | Các tia LiDAR toả ra theo góc, càng xa thì khoảng cách giữa hai tia càng lớn, nên vật nhận được ít tia (giả thuyết) | Xe con #8 ở 34,3 m chỉ còn 76 điểm, so với 1287 điểm của xe con #2 ở 9,0 m cùng frame. Bản đầu hộp #8 chỉ cao 1,17 m vì cụm điểm thấp; đã giữ đáy và đặt chiều cao 1,50 m theo bảng 4.3, đồng thời bật occluded vì #8 bị #2 che | Vẽ nếu thấy khoảng 15–20% thể tích hoặc suy luận được; không thì bỏ qua và ghi LOW_VISIBILITY. #8 vẫn nhận ra được hình hộp nên đã vẽ |
| 3. Phản xạ thấp / ít điểm bất thường | s02f41 / `t4-3-phan-xa-thap.png` / frame của tôi | Thân xe tối màu hoặc nhiều kính phản xạ ít tia laser về cảm biến (giả thuyết, chưa đối chiếu được màu xe) | Xe con #2 ở 26,3 m có 214 điểm, ít hơn xe con #1 ở xa hơn (28,5 m, 325 điểm); intensity trung bình trong hộp #2 là 0,3, so với 1,4 trong hộp #1 | Chỉ ghi giả thuyết, không khẳng định nguyên nhân; vẫn vẽ vì đủ cơ sở |
| 4. Điểm lạ | s03f13 / `t4-4-diem-la.png` / frame của tôi | Phản xạ mạnh từ đèn xe, vật phản quang hoặc kim loại (giả thuyết; chưa có bằng chứng của một chiếc xe) | Một số điểm sáng lên (intensity cao hơn hẳn xung quanh), không nằm trong hộp nào và không ghép thành hình một chiếc xe; cụm sáng lớn nhất ở bên trái khoảng 6 m, cao 0,7–1,8 m trên mặt đường | Không gán thành vật |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f22, 6, Car (gần nhất) | −0,942 m | 1,426 m | −1,655 m | 3,40 m | 3,53 m | 270,0° | Chạm đường (lệch 0,05 m so với −1,7 m; `ground_gap_m` 0,08 m) |
| s04f50, 8, Car (xa nhất trong 50 m) | −1,052 m | 1,386 m | −1,745 m | 49,67 m | 49,68 m | 274,1° | Chạm đường (lệch 0,05 m; `ground_gap_m` 0,00 m) |
| s05f43, 14, Truck | −1,491 m | 2,359 m | −2,671 m | 42,42 m | 42,44 m | 101,7° | z đáy thấp hơn −1,7 m tới 0,97 m, nhưng `ground_gap_m` chỉ −0,03 m: mặt đường chỗ này thấp hơn, cuboid vẫn chạm đường |

(a) Gần nhất: s01f22#6 Car, `dist_m` 3,40 m, r 3,53 m. Xa nhất trong phạm vi chấm: s04f50#8 Car, `dist_m` 49,67 m, r 49,68 m. Hai cuboid s01f22#10 (53,87 m) và s01f22#11 (`dist_m` 59,26 m, r 59,27 m) nằm ngoài 50 m nên không được chấm.

(b) Người đi bộ s01f44#10: l 0,40 m, w 0,63 m, h 1,56 m, nằm trong khoảng người lớn của bảng 4.3 (0,4–0,9 × 0,5–0,9 × 1,50–1,95 m). Xe con s05f07#1: l 4,76 m, w 1,85 m, h 1,76 m, nằm trong khoảng SUV/minivan (4,4–5,3 × 1,80–2,10 × 1,65–2,10 m); so với khoảng sedan thì chiều cao vượt (1,40–1,60 m). Tính cả bài, số cuboid khớp một dòng của bảng 4.3: xe con 38/85, xe tải 6/9, xe hai bánh 3/10, người đi bộ 1/4, xe buýt 0/8. Chiều hay lệch nhất là chiều cao xe con: bản đầu có 11 cuboid thấp hơn 1,2 m, trong đó 9 cuboid ở 34–47 m chỉ có 40–85 điểm. Giả thuyết: ở xa chỉ còn vài tia LiDAR trúng thân xe, nên cụm điểm thấp hơn xe thật, và hộp vẽ theo cụm bị thấp theo. Với 9 cuboid này, tôi giữ đáy trên mặt đường và đặt chiều cao 1,50 m, giữa khoảng 1,40–1,60 m của sedan trong bảng 4.3. Riêng s01f22#8 bị chìm 0,41 m nên nâng đáy lên mặt đường trước. s05f07#8 (14 m, 567 điểm) bị lơ lửng 0,89 m: đã hạ đáy về mặt đường và đo lại chiều cao từ điểm của chính nó (1,83 m). s05f07#15 (24 m, cao 0,78 m) giữ nguyên, vì không đo được mặt đường quanh hộp để biết đáy có chạm đường không. Xe buýt lệch vì bề rộng 2,7–3,3 m vượt khoảng hẹp 2,50–2,60 m.

(c) Xe cùng chiều phía trước: s04f35#7 Car (làn mình, 27,6 m phía trước) có `yaw_deg` 268,9°, gần 270°. Xe ngược chiều: s05f07#3 Car (bên trái 13 m) có `yaw_deg` 88,3°, gần 90°. Hai hướng này khớp chuyển động đo được giữa frame trước và sau: xe s04f35#7 đi về −y khoảng 13 m/s, xe s05f07#3 đi về +y khoảng 8 m/s.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s03f13, 1, Car | 8,62 m | 1895 |
| s05f07, 7, Car | 14,91 m | 664 |
| s02f41, 3, Car | 23,53 m | 203 |
| s02f06, 13, Car | 31,23 m | 78 |

Xa gấp khoảng 1,7 lần (8,6 → 14,9 m) thì số điểm còn khoảng 1/3 (1895 → 664); xa gấp khoảng 3,6 lần (8,6 → 31,2 m) thì còn khoảng 1/24 (1895 → 78), tức ở xa số điểm giảm nhanh hơn 1/d². Trung vị số điểm của xe con theo khoảng 0–10, 10–20, 20–30, 30–50 m là 1663, 645, 202, 82, gần khớp đường cong ở slide (1968, 718, 214, 72 điểm ở 0–10, 10–20, 20–30, 30–40 m).

Tự kiểm. Hai cuboid đã sửa sau `selfcheck` (cờ length < width): s01f22#6 Car xoay 90°, đổi dài và rộng (2,33 × 4,55 m thành 4,55 × 2,33 m, yaw 0° thành 270°); s05f07#2 Truck xoay 90°, đổi dài và rộng (2,95 × 5,47 m thành 5,47 × 2,95 m, yaw 178,6° thành 268,6°). s01f22#7 Bus cũng xoay 90° và đổi dài, rộng (3,15 × 12,73 m thành 12,73 × 3,15 m, yaw 0° thành 270°), đầu xe theo ảnh camera. Ngoài ra đã xoay 180° cho 67 cuboid bị ngược đầu, và xoay 90° cho s01f22#9, #10. Hộp nào cần sửa được chọn bằng script, theo hai căn cứ: chuyển động của cụm điểm giữa frame liền trước và liền sau (cách 1 s, đã bù chuyển động của xe mình); và quy tắc làn xe chạy bên phải cho xe đứng yên ở làn mình, bên phải và làn ngay bên trái (x < 4 m). Hai căn cứ này không mâu thuẫn ở hộp nào. Footprint giữ nguyên nên BEV-IoU không đổi; bản sao lưu annotation ở `work/backup/`. Sửa thêm sau `selfcheck`: đáy lơ lửng s03f52#2 Bus (0,71 m) và s05f07#8 Car (0,89 m) được hạ về mặt đường; s01f22#8 bị chìm 0,41 m được nâng lên; s01f22#8 và #11 xoay 90°, đổi dài và rộng; chiều cao của 9 xe con ở xa (xem (b)). Bật occluded cho 19 cuboid bị một hộp gần hơn che từ 30% góc nhìn trở lên, ví dụ s01f44#7 sau #3. Cảnh báo giữ nguyên: 10 cờ kích thước. Đó là bề rộng của xe con s01f22#6, #10, s05f43#1 (2,33–2,49 m) và xe buýt s02f06#5 (3,32 m); chiều dài của hai xe con ở xa s01f22#9, #11 và của hai xe tải s01f44#7, s05f43#14 (2,40–2,93 m); chiều cao của s05f07#15 (xem (b)) và xe buýt s05f43#3. Cụm điểm của các hộp này không đủ để đo lại. 13 cờ "điểm sát mép" cũng giữ nguyên: chúng ở các xe đỗ sát nhau (ví dụ s04f50#1, #2 cách nhau khoảng 3 m), có thể là điểm của xe bên cạnh.

Đổi kiểm với 2A202603243, xem trên màn hình. Hai bên so số cuboid từng frame (bảng A của tôi có 5–23 cuboid mỗi frame, tổng 116): không khác biệt nhiều. Kiểm chung từng ảnh thì kết quả giống nhau. Toạ độ không trùng nhau, nhưng vị trí tương đối của các hộp khi quan sát không khác biệt rõ, nên tôi không phải sửa cuboid nào.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Model 3D học trên nhãn này phải đoán vị trí, kích thước và hướng của vật trong hệ toạ độ của xe, tính bằng mét, vì việc lập đường đi và phanh cần khoảng cách thật; còn kích thước pixel đổi theo camera và khoảng cách, nên cùng một chiếc xe ở gần và ở xa trông rất khác nhau. Vật thưa điểm (ở xa, bị che, phản xạ thấp) không cho đủ điểm để đo trực tiếp, nên cần quy tắc riêng (dựa vào bảng 4.3, bật occluded, bỏ qua khi không đủ cơ sở), để model không học hộp sai kích thước hoặc học cụm nhiễu thành vật.

(b) Cách dùng AI:
- Công cụ: Claude Code (Claude Opus 5.5), agent chạy lệnh trên máy tôi; app `cvat-autolabel` tôi viết cùng agent, với engine `fusion3d` (YOLO11 trên ảnh camera, kết hợp point cloud LiDAR). Thầy đã cho phép và khuyến khích dùng hoặc viết tool để làm bài.
- Câu hỏi chính: cài `.venv` và `cvat-sdk`, điền `configs/lab.ini`, chuyển dữ liệu vào `data/data-VF`, chạy `dry`, `task`, `task --code HC485087`, `sync`, `check_submission.py`; viết tài liệu `docs/D13_JOB_LABEL_SPEC.md` mô tả job CVAT; xây engine cuboid 3D cho `cvat-autolabel` và thử trên các bản copy của task 63 (`lab-63-*`, mentor cho phép) trên CVAT máy tôi, đo so với các frame tôi tự sửa; nâng CVAT trên máy lên 2.84.0 để xem cuboid chiếu lên ảnh camera; liệt kê việc còn thiếu trước khi nộp.
- Dùng kết quả: agent không mở ảnh camera, ảnh chụp màn hình hay `calib.json`. Agent có đọc point cloud bằng script chạy trên máy, chỉ in ra con số: độ cao mặt đường ở mục 2, chuyển động giữa các frame. Mô hình trong app đọc ảnh camera và point cloud ngay trên máy, không gửi đi đâu. Agent tính các con số ở mục 1 và mục 5 bằng script từ bảng A và phiếu tự kiểm. Agent viết nháp phần cách dùng CVAT (mục 1), mục 6(a), phần số liệu và ghi chú chuyển động ở mục 2 và 3, và mục 6(c). Theo yêu cầu của tôi, agent sửa 84 cuboid trên CVAT bằng script (mục 5, phần tự kiểm): hướng của 74 cuboid, đáy hoặc chiều cao của 11 cuboid, bật occluded cho 19 cuboid. Agent đọc tên frame trên ảnh chụp bằng OCR của Windows chạy trên máy, chỉ lấy ra tên frame. Agent viết phần số liệu ở mục 4 từ point cloud, theo mô tả của tôi. Tôi kiểm các phần trên và viết các nhận xét cần nhìn ảnh.
- Bản đầu của 116 cuboid có nhiều kích thước trùng đúng cận dưới của bảng 4.3: 42/85 xe con dài 3,800 m, 32/85 xe con rộng 1,700 m, 5/8 xe buýt dài 10,000 m. Không cuboid nào có `yaw_deg` từ 180° trở lên. Các giá trị đó không phải số đo từ point cloud, nên tôi coi kích thước và hướng là hai phần yếu nhất, và đã sửa như ở mục 5.

(c) Điều còn chưa chắc:
- Hướng của các xe đứng yên ở bên trái xa hơn 4 m vẫn giữ yaw gần 90°, ví dụ s01f22#2, s02f06#4, s05f43#1, #22. Chuyển động không cho biết hướng, nên cần đối chiếu đèn pha, đèn hậu trên ảnh camera.
- Hướng của các xe chạy ngang ở ngã tư (yaw gần 0°) và của 4 người đi bộ cũng chưa chắc.
- Ảnh `t2-a-car` và `t2-b-bus-truck` chụp trước khi sửa hướng, nên mũi tên trong ảnh còn là hướng cũ.
- Hai cuboid ngoài 50 m (s01f22#10, #11) không được chấm.
- Occluded mới chỉ xét vật bị một cuboid khác che. Vật bị tường, cây hay vật không vẽ che thì chưa được bật.
