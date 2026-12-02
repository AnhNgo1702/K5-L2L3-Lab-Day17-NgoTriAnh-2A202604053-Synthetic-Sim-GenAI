# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đường yếu, hai bên là nhà gạch đỏ và nhà trắng. Bus chắn ngang đường, người mặc đồ kaki băng qua trước bánh trước (thấy toàn thân). Mặt đường hơi ẩm, không thấy mưa và không có xe con. Đúng ý S-01 ở phần bus và người băng ngang, nhưng thiếu mưa và xe khác.
- Nhận xét nhãn: bus [224,73,579,242] và person [528,208,42,128] ôm sát. 14 object (3 người, 11 xe) ẩn hoàn toàn nên không có box, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên ~75 và tăng độ ướt mặt đường để rõ hạt/vệt mưa; thêm xe con chạy phía trước bus theo S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá bên phải, cành thông góc trên trái che nhẹ nóc bus. Người đồ kaki bị ép sát giữa bánh trước bus và tường. Đường ẩm bóng nhưng không có mưa và xe khác; bus rộng 659 px (chiếm ~69% bề ngang).
- Nhận xét nhãn: bus [96,52,659,271] (vis 0,938 do cành cây che) và person [620,207,48,145] ôm sát, chính xác. 39 object đều ẩn nên số liệu actor không phản ánh đúng mật độ nhìn thấy.
- Cần cải thiện kịch bản: Tránh spawn sát tường để người có khoảng trống băng ngang; đặt khoảng cách bus ngẫu nhiên 10–16 m và tránh vị trí có cây rủ che khuất.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, sương mỏng mờ nền (ảnh rõ sương 12 và đường ẩm nhất lô). Bus nằm ngang giữa đường, người băng qua trước bus thấy rõ toàn thân; đường trống, không có xe con.
- Nhận xét nhãn: bus [133,75,569,240] (vis 0,987) và person [394,210,40,120] sát. 5 xe ẩn hoàn toàn, nhãn chuẩn, không thiếu.
- Cần cải thiện kịch bản: Giữ làm mẫu nền sạch nhưng bổ sung xe con chạy chậm phía trước và tăng hiệu ứng mưa rơi rõ rệt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây lớn bên trái che một phần bus; người đứng sát gốc cây và bánh sau trong vùng tối, khó tách nền. Xa bên phải có xe đỏ bật đèn pha, nền có sương nhẹ. Là một trong số ít ảnh thấy được xe con và có vật cản che khuất.
- Nhận xét nhãn: car #16 [774,227,129,39] (vis 1,0) ôm sát; person [264,200,44,123] sát nhưng trùng tông tối với cây; bus vis 0,926 do cây che; 34 object ẩn.
- Cần cải thiện kịch bản: Giữ làm mẫu hard case có cây che; bổ sung thêm frame người ló nửa thân từ sau bus hoặc gốc cây thay vì luôn lộ toàn thân.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus quá lớn (rộng 713 px, chiếm 74% khung và sát mép trái 20 px); bên phải là vỉa hè gạch đỏ và chậu hoa. Người đứng giữa đường trước bus, thấy toàn thân. Trời tối xám, đường hơi ẩm, không mưa, không xe.
- Nhận xét nhãn: person [409,205,46,156] và bus [20,25,713,316] sát. car #4 [444,295,77,5] (vis 0,012, diện tích 385 px²) chỉ là vệt mỏng 5 px dưới gầm bus — nhãn rác cần lọc.
- Cần cải thiện kịch bản: Lùi bus ra xa để không chiếm quá nhiều khung hình; áp dụng ngưỡng lọc min_visible >= 0,3 và diện tích >= 400 px² để loại nhãn rác dưới gầm xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường rộng ban đêm, nền là nhà mái đỏ và tường rào trái, mặt đường hơi bóng. Người đi bộ băng ngang trước bus, thấy toàn thân; không có xe khác và không mưa.
- Nhận xét nhãn: bus [180,69,628,255] (vis 0,985) và person [560,208,44,138] sát; 10 object ẩn. Nhãn chính xác, không thiếu.
- Cần cải thiện kịch bản: Bố cục trùng lặp với ảnh 01, 03 (bus vuông góc, người đi ngang); nên xoay bus chéo 20–30° và đổi hướng di chuyển của người.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Vỉa hè bên trái có sedan xanh đậm đỗ sát mép khung, bên phải là nhà gạch đỏ. Người đi bộ băng ngang trước bus; dưới gầm bus hắt ánh đèn đỏ của xe khuất. Đường hơi bóng, không có mưa.
- Nhận xét nhãn: car #12 [0,233,207,71] (vis 0,935) sát nhưng bị cắt biên trái, cần gắn cờ truncated. car #7 [428,283,82,18] (vis 0,183, cao 18 px) lộ qua gầm bus cần lọc; person [500,211,38,119] sát.
- Cần cải thiện kịch bản: Giữ làm mẫu có xe đỗ ven đường; đánh dấu truncated cho xe chạm biên và thêm xe chạy phía trước bus.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/gầm cầu với đèn huỳnh quang trần, tường gạch trắng và trụ bê tông lớn bên trái. Không thấy bầu trời nên mất bối cảnh chập tối/mưa; người đứng sát trụ cạnh bánh sau bus. Sai hoàn toàn kịch bản S-01.
- Nhận xét nhãn: person [272,208,49,138] và bus [190,68,606,260] sát. car #2 [240,286,38,9] (vis 0,031, 342 px²) là vệt dưới gầm bus cần lọc; 18 object ẩn.
- Cần cải thiện kịch bản: Loại bỏ điểm spawn trong hầm/gầm cầu khỏi S-01 (dùng raycast kiểm tra góc nhìn thấy trời) hoặc tách thành kịch bản riêng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngã tư cạnh nhà trắng cao tầng bên phải; người băng ngang trước bus theo hướng chéo nhẹ, thấy toàn thân. Mặt đường ướt nhẹ phản chiếu đèn đường; không có xe con và không thấy mưa.
- Nhận xét nhãn: bus [107,52,614,275] (vis 0,988) và person [506,209,43,133] sát; 6 object ẩn. Nhãn đúng, không thiếu.
- Cần cải thiện kịch bản: Dùng làm mẫu tốt nhưng cần bổ sung mưa rơi rõ nét, thêm xe con phía trước và người thứ hai khuất sau bus.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư, có nhà gỗ, bãi cỏ xanh bên phải và hàng cây phía sau. Người đi bộ ở gần bánh sau bên trái bus; đèn đường yếu, không thấy mưa và không có xe.
- Nhận xét nhãn: bus [122,67,604,255] (vis 0,98) và person [318,210,45,129] sát; 3 object ẩn. Nhãn chuẩn.
- Cần cải thiện kịch bản: Giữ làm mẫu bối cảnh đường nhỏ khu dân cư, bổ sung thêm 1–2 xe con đỗ ven đường để tăng tính thực tế.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có hàng rào gạch phải, cây lá vàng và cột đèn sát mép trái. Người đứng gần đầu bus, nền mờ nhẹ; đường trống, không xe, không mưa.
- Nhận xét nhãn: person [479,212,38,115] sát và nhỏ (cao 115 px); bus [157,78,544,239] (vis 0,989); 1 xe ẩn. Nhãn tốt.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách người–camera (hiện người luôn cao 113–163 px), đặt thêm người ở khoảng cách 20–30 m phía trước bus.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus sát mép trái (x = 46 px, rộng 680 px, chiếm 71% khung), bên phải là dãy nhà có ban công. Người đứng đè lên bánh sau trái của bus nhưng vẫn thấy toàn thân; không mưa, không xe khác.
- Nhận xét nhãn: person [242,204,52,146] và bus [46,32,680,302] sát. Do người chồng lên bánh bus nên ranh giới hai mask kề nhau, cần lưu ý khi train segmentation; 34 object ẩn.
- Cần cải thiện kịch bản: Lùi bus để lộ toàn thân xe và tạo khoảng trống hai bên; thêm frame người ló ra từ sau bus.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải có vệt lóa trắng gắt (do đèn pha/đèn đường), thiếu tự nhiên. Người băng qua trước đầu bus; phía sau bus lấp ló một xe nhỏ ở mép trái và vệt sáng dưới gầm. Không thấy mưa.
- Nhận xét nhãn: car #17 [222,235,23,29] (vis 0,265) là xe thật nhưng quá nhỏ và khuất nhiều, cần quyết định thống nhất việc lọc hay giữ làm hard case; car #2 [256,284,80,6] (vis 0,028) là vệt gầm xe rác; person [513,221,36,113] sát; 24 object ẩn.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha để tránh cháy sáng trên tường, tránh đặt bus sát tường và thống nhất ngưỡng lọc vis < 0,3 toàn lô.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Phía sau là tường đá xám, bên phải có xe thể thao đỏ, bên trái có cột đèn. Người đi bộ băng ngang trước bánh trước bus (thấy toàn thân). Một trong số ít ảnh thấy rõ xe con, nhưng không có mưa.
- Nhận xét nhãn: car #14 [779,227,181,59] (vis 0,968) sát nhưng chạm biên phải (x+w = 960), cần gắn cờ truncated. person [354,208,48,140] và bus [130,66,615,263] sát; 30 object ẩn.
- Cần cải thiện kịch bản: Giữ làm mẫu có xe con, nhưng điều chỉnh vị trí spawn để xe chạy phía trước bus đúng theo S-01 thay vì nằm lệch bên phải.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá sát bên phải, đường vạch vàng ẩm; người bị kẹp giữa mũi bus và tường nên không có không gian băng ngang. Đèn đường sáng, không mưa và không có xe.
- Nhận xét nhãn: person [650,211,38,122] và bus [175,86,564,230] sát. Có tới 41 object ẩn (11 người, 30 xe) không xuất hiện trong khung hình.
- Cần cải thiện kịch bản: Đặt bus ở lòng đường rộng, tránh sát tường và kiểm soát mật độ dựa trên số object thực sự hiển thị trong camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh hiếm hoi (cùng ảnh 28) có 2 người nhìn thấy: ngoài người chính đồ kaki còn một phụ nữ áo xanh lá đứng trên vỉa hè phải. Nền có ghế đá, bụi cây và nhà gạch; đường ẩm nhẹ, không mưa, không xe.
- Nhận xét nhãn: person #3 [604,207,48,145] và #7 [759,187,53,187] đều sát (#7 cao hơn do đứng gần camera); 4 object ẩn, không thiếu nhãn.
- Cần cải thiện kịch bản: Nhân rộng kịch bản đa người (tối thiểu 1/3 số frame), nhưng cần cho người thứ hai di chuyển hoặc ló ra từ sau bus thay vì chỉ đứng yên trên vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người băng ngang gần bánh sau trái bus. Đường vạch vàng đôi, bên phải có tường gạch và bãi cỏ, sương nhẹ; không mưa, không xe. Camera đặt gần khiến bus cao tới 298 px.
- Nhận xét nhãn: person [278,206,53,148] và bus [139,39,656,298] sát (mask người và bánh xe kề nhau); 1 xe ẩn.
- Cần cải thiện kịch bản: Thay đổi khoảng cách camera–bus linh hoạt trong khoảng 10–18 m để tránh bus quá to, đồng thời thêm xe con phía trước.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Mặt đường ướt bóng phản chiếu ánh đèn rõ nhất lô (cùng ảnh 21), có mũi tên chỉ hướng; bên phải là hàng rào trắng và cây lớn. Người băng ngang trước bus, thấy toàn thân; không thấy hạt mưa và không có xe.
- Nhận xét nhãn: person [530,205,52,163] sát (người cao nhất lô: 163 px); bus [102,46,726,292] (vis 0,986) rộng 726 px, chiếm tới 76% khung; 26 object ẩn.
- Cần cải thiện kịch bản: Giữ mặt đường ướt bóng nhưng bổ sung hạt mưa rơi và lùi bus ra xa để giảm tỷ lệ chiếm khung.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, vạch dừng rõ, nhà gạch đỏ sáng đèn ở nền. Người đi bộ băng qua sau đuôi bus; đường trống trơn không có xe dừng đèn đỏ nên thiếu thực tế, không thấy mưa.
- Nhận xét nhãn: person [501,210,27,126] hẹp nhất lô (27 px do góc nhìn nghiêng) nhưng sát; bus [215,80,582,237] đúng; 4 xe ẩn.
- Cần cải thiện kịch bản: Cấu hình Traffic Manager để xe dừng xếp hàng khi gặp đèn đỏ, đồng thời bổ sung hiệu ứng mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu vượt với trụ bê tông, hậu cảnh lộn xộn và ánh đèn vàng nhân tạo làm mất không khí chập tối. Người đi bộ ở gần bánh sau bus; đường ẩm, không mưa, không xe.
- Nhận xét nhãn: person [583,209,41,128] và bus [150,63,594,258] (vis 0,986) sát; 14 object ẩn.
- Cần cải thiện kịch bản: Hậu cảnh gầm cầu làm lệch phân phối ngoài trời; cần loại bỏ hoặc tách nhóm gầm cầu (ảnh 20, 23, 26) và chỉ chọn điểm spawn thấy trời.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường ướt phản chiếu tốt, sương nhẹ, đèn giao thông đỏ ở xa. Người băng ngang trước bus; phía sau bus bên trái có sedan tối lộ nửa đầu xe (nửa sau bị bus che). Không thấy mưa.
- Nhận xét nhãn: car #4 [49,234,129,77] (vis 0,58) ôm sát phần lộ ra — mẫu xe bị che khuất rất tốt nên giữ. car #2 [307,294,6,2] (vis 0,001, 9 px) là nhãn rác cần lọc; person [255,206,54,154] và bus [161,60,687,271] sát.
- Cần cải thiện kịch bản: Giữ làm mẫu chuẩn, tăng cường các frame xe lấp ló sau bus tương tự và lọc bỏ các box rác siêu nhỏ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm: trụ bê tông trái che đuôi bus, tường gạch trắng, ánh sáng đèn huỳnh quang trắng, không có bầu trời. Người đi bộ gần bánh trước bus; sai bối cảnh chập tối mưa của S-01.
- Nhận xét nhãn: bus [230,74,552,249] (vis 0,862) ôm đúng phần thấy được sau trụ; person [574,208,44,137] sát; 19 object ẩn.
- Cần cải thiện kịch bản: Loại nhóm ảnh trong hầm (ảnh 08, 22, 24 — chiếm 3/30 ảnh) khỏi S-01 hoặc tách thành kịch bản hầm riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới giàn thép vàng, bên phải là nhà gạch đỏ, bên trái có ghế đá và bụi cây. Ảnh sáng đều như ban ngày do đèn gầm cầu, lệch hẳn tông chập tối. Người đứng giữa đường trước bus; không xe, không mưa.
- Nhận xét nhãn: person [485,206,49,153] và bus [159,51,683,282] sát; 1 xe ẩn. Vật tối cắt mép phải không thuộc 3 class nên không gán nhãn là đúng.
- Cần cải thiện kịch bản: Kiểm tra lại góc mặt trời và nguồn sáng gầm cầu để tránh ảnh sáng như ban ngày; loại điểm spawn dưới giàn cầu khỏi S-01.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm/gara với đèn trần trắng và mặt đường tối đen; trụ bê tông lớn chắn giữa thân bus (chỉ còn 66% diện tích). Người đứng sát trụ, chìm hẳn vào bóng tối; sai bối cảnh S-01.
- Nhận xét nhãn: bus [109,59,628,274] (vis 0,66) gộp chung 1 box cho hai nửa bus bị trụ chia cắt là đúng chuẩn instance. person [304,207,53,150] (vis 1,0) đúng nhưng tương phản quá thấp.
- Cần cải thiện kịch bản: Loại ảnh hầm khỏi S-01; nếu muốn giữ tình huống vật cản che bus thì cần đặt ở ngoài trời đủ sáng để thấy rõ người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vòng xoay có vạch sang đường rõ ở tiền cảnh. Ảnh tối nhất lô, bus gần như đen đặc, đúng chất chập tối; phía sau bus bên phải có xe đỏ bật đèn pha. Người đứng gần đầu bus nhưng lệch khỏi vạch sang đường; không mưa.
- Nhận xét nhãn: car #6 [664,235,57,36] (vis 0,457) sát phần lộ ra nên giữ; car #2 [294,283,3,3] (vis 0,002, 7 px) là nhãn rác cần lọc; person [538,211,33,117] và bus [145,69,547,248] sát.
- Cần cải thiện kịch bản: Giữ làm mẫu ánh sáng yếu, nhưng cho người đi đúng trên vạch kẻ đường và bật đèn bus để tránh chìm hẳn vào nền tối.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn thép/gỗ vàng, mặt đường ẩm, hậu cảnh rối. Người băng qua trước bus; phía xa bên trái có một chiếc xe cực nhỏ, không thấy mưa.
- Nhận xét nhãn: car #4 [113,230,9,4] (27 px) dù vis 1,0 nhưng nhỏ hơn nhiều so với ngưỡng 20×20 nên phải lọc; person [482,209,48,146] và bus [211,52,654,279] sát.
- Cần cải thiện kịch bản: Loại hoặc tách riêng nhóm gầm cầu; bố trí xe cộ ở khoảng cách gần hơn để thu được mẫu xe kích thước trung bình.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Nửa trái khung hình bị tường đen đổ bóng che khuất, bus đỗ sát tường làm khuất phần đuôi; bên phải là tường đá sáng. Người đi bộ ở đuôi bus chìm trong vùng tối, rất khó nhận diện bằng mắt thường; không xe, không mưa.
- Nhận xét nhãn: person [383,209,29,131] (vis 1,0) hẹp và tối nhưng đúng; bus [342,78,492,243] ôm sát phần lộ ra; 12 object ẩn.
- Cần cải thiện kịch bản: Tránh đặt bus sát tường cao đổ bóng; nếu tạo mẫu thiếu sáng có chủ đích thì cần đảm bảo người có tối thiểu một phần ánh sáng chiếu vào.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư rộng, tòa nhà bên phải nhiều cửa sổ sáng đèn. Có 2 người: người chính đồ kaki ở đầu bus và một người mặc đồ tối đứng xa bên phải; đường trống, không xe, không mưa.
- Nhận xét nhãn: person #3 [665,206,53,152] và #29 [904,207,40,92] (vis 0,999) đều sát và hợp lệ; bus [97,61,670,274] sát; 35 object ẩn.
- Cần cải thiện kịch bản: Người thứ hai đứng quá xa và không tương tác với bối cảnh; cần thêm người đang di chuyển và người bị bus che khuất một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn giao thông đứng chắn ngay trước mũi bus. Người băng ngang trước bus; dưới gầm bus có ánh đèn đỏ của xe khuất, đường hơi ẩm, không mưa.
- Nhận xét nhãn: person [404,209,40,131] sát; bus [227,75,598,245] (vis 0,982) ôm xuyên qua cột đèn là đúng. Không gán nhãn xe khuất hoàn toàn sau bus là hợp lý; 10 object ẩn.
- Cần cải thiện kịch bản: Giữ làm mẫu vật cản che mũi bus, bổ sung mưa rơi và thêm xe con chạy phía trước.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có vệt lóa trắng gắt do đèn pha, bên trái có cột đèn. Người đứng ở bánh trước bus phía phải; dưới gầm bus lộ hai đốm đèn hậu xe khuất, không thấy mưa.
- Nhận xét nhãn: car #2 [295,278,81,11] (vis 0,094, cao 11 px) lộ qua gầm bus là nhãn rác cần lọc; person [599,211,38,117] và bus [275,89,539,226] sát; 34 object ẩn.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha chống lóa tường, tránh đặt cảnh sát tường và lọc bỏ nhãn xe dưới gầm bus.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  - Mưa và ánh sáng lệch chuẩn S-01: Toàn bộ 30/30 ảnh không thấy hạt hay vệt mưa (rain = 42 chỉ tạo độ bóng nhẹ ở ảnh 03, 08, 18, 21; fog = 12 rõ nhất ở 03, 21). Có 6/30 ảnh (20%) rơi vào hầm (08, 22, 24) hoặc gầm cầu (20, 23, 26) nên không thấy bầu trời, dùng ánh sáng đèn trần (ảnh 23 sáng như ban ngày), trong khi ảnh 24 và 27 quá tối khiến người chìm vào bóng.
  - Bố cục và đối tượng người đơn điệu: Bus luôn nằm ngang vuông góc (30/30 ảnh), chiếm 51–76% bề ngang (trung bình ~63%). Người chính luôn dùng 1 mẫu đồ kaki, cao 113–163 px, đỉnh box cố định quanh y = 200–221 và lộ toàn thân (vis = 0,999–1,0) ở 30/30 ảnh. Chỉ 2/30 ảnh (16, 28) có người thứ hai; hoàn toàn thiếu tình huống người bị bus che hoặc đang ló ra từ sau bus.
  - Giao thông thưa thớt và nhiều nhãn rác: Trong 533 actor được sinh ra chỉ có 76 object có bbox (30 bus, 32 người, 14 xe — ~86% bị khuất hoàn toàn). Chỉ 5/30 ảnh (04, 07, 14, 21, 25) có xe con dùng được, 25/30 ảnh thiếu hẳn xe phía trước theo S-01. Trong 14 box car có tới 9 nhãn rác cần loại: 8 vệt sáng dưới gầm bus/quá nhỏ (05, 07, 08, 13 [2 box], 21, 25, 30) và 1 xe 9×4 px (ảnh 26), đều dưới 20×20 px hoặc vis < 0,3.
- Tình huống còn thiếu: (1) Người ló nửa thân từ sau bus (tình huống nguy hiểm cốt lõi của S-01); (2) Xe con chạy trước bus, xe ngược chiều và xe bị bus che một phần (như ảnh 21); (3) Cảnh đông người (2–3 người/frame), đa dạng trang phục và khoảng cách xa 20–30 m; (4) Bus xoay góc chéo và thay đổi cự ly; (5) Mưa nhìn thấy rõ kèm phản chiếu đèn trên đường ướt; (6) Mẫu bị che khuất mức trung bình (vis = 0,3–0,7).
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết & ánh sáng: Tăng rain từ 42 lên ~75, wetness = 80, fog ~20; giữ góc mặt trời -8° nhưng kiểm tra độ sáng trung bình khung hình để loại bỏ ảnh quá tối hoặc cháy sáng.
  - Điểm spawn: Dùng raycast kiểm tra góc nhìn thấy trời để loại bỏ hầm/gầm cầu khỏi S-01 (tách kịch bản hầm riêng nếu cần) và giữ khoảng cách tối thiểu >= 3 m tới tường.
  - Bus: Xoay góc yaw ngẫu nhiên 70–110°, đặt cự ly 8–18 m để bus chiếm tối đa 60% bề ngang ảnh.
  - Người đi bộ: Sử dụng tối thiểu 6 mẫu walker khác nhau (1–3 người/frame ở cự ly 8–30 m) với 3 hành vi: băng ngang, đứng chờ và ló ra từ sau bus (che 30–70% thân).
  - Phương tiện: Bố trí 1 xe dẫn đầu cách bus 15–25 m, bật Traffic Manager tuân thủ đèn đỏ để tạo hàng xe chờ tại ngã tư; kiểm soát mật độ theo số object thực tế thấy được trên camera (mục tiêu trung bình >= 2 xe/frame).
  - Hậu xử lý nhãn & lấy mẫu: Lọc bỏ box person/car có diện tích < 400 px² (20×20 trên ảnh 960×540) hoặc vis < 0,3; gắn cờ truncated cho object chạm biên; gom các ca vis = 0,3–0,7 thành tập đánh giá riêng. Chạy tối thiểu 5 seed với bước nhảy frame đủ lớn và kiểm tra tự động độ đa dạng trước khi chốt lô.
