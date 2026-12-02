# Báo cáo ảnh sinh bằng AI

## Công cụ và cách sinh ảnh

- Công cụ: Google Colab, chạy nguyên đoạn mã mẫu trong `GUIDE.md` bằng thư viện Diffusers và PyTorch.
- Model: `stable-diffusion-v1-5/stable-diffusion-v1-5` (Stable Diffusion 1.5), sử dụng `StableDiffusionPipeline`, `torch.float16`, chạy trên CUDA.
- Kích thước: 768 × 432 px. Mỗi nhóm sinh 5 ảnh, tổng cộng **25 ảnh sinh ra, giữ lại 25 ảnh, loại 0 ảnh**.
- Mã mẫu không đặt seed cố định nên chưa bảo đảm tái tạo chính xác từng ảnh khi chạy lại. Số bước suy luận và guidance scale không được truyền riêng trong mã mẫu.
- Gán nhãn bằng CVAT, xuất XML định dạng CVAT 1.1 tại `ai_images/boxes.xml`.

## Prompt đã sử dụng

| Nhóm | Prompt | File ảnh |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | `g1_00.png`–`g1_04.png` |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | `g2_00.png`–`g2_04.png` |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | `g3_00.png`–`g3_04.png` |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | `g4_00.png`–`g4_04.png` |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | `g5_00.png`–`g5_04.png` |

## Nhận xét chất lượng và mức đáp ứng kịch bản

| Nhóm | Quan sát thực tế | Hạn chế |
|---|---|---|
| G1 | Có trẻ em, đường dân cư, cây xanh, dây điện và phương tiện đỗ bên đường. `g1_04.png` có xe buýt và nhiều người. | Chưa thể hiện rõ hành động trẻ bước ra từ sau xe buýt. Nhiều phương tiện giống xe van hơn xe buýt; trẻ thường đứng tách khỏi xe. Cần sinh bổ sung ca trẻ bị xe buýt che một phần. |
| G2 | Thể hiện rõ đường ướt, ánh đèn ban đêm và phản chiếu đỏ, vàng, xanh; `g2_02.png` có nhiều người. | Một số ảnh nhòe mạnh, ánh sáng rực quá mức. `g2_03.png` có góc máy rất thấp sát mặt đường; `g2_03.png` và `g2_04.png` chưa có người băng qua rõ ràng. Đường ướt rõ hơn dấu hiệu mưa đang rơi. |
| G3 | Ngõ hẹp, nhà sát đường, dây điện, xe hai bánh và sinh hoạt đường phố tương đối đa dạng. | `g3_01.png` khá vắng; số ô tô đỗ ít, chưa đạt đầy đủ ý “nhiều người và xe đỗ”. Một số người nhỏ hoặc nhòe; chưa thể hiện rõ mọi hành vi đi bộ. |
| G4 | Sương mù và suy giảm tương phản rõ, bổ sung điều kiện tầm nhìn hạn chế. Có phương tiện ở `g4_00.png`, `g4_02.png` và người đi xe hai bánh ở `g4_03.png`. | `g4_01.png`, `g4_04.png` gần như chỉ có đường và cảnh nền. Các đối tượng yêu cầu trong prompt chưa cùng xuất hiện rõ; nhóm còn thiếu người đứng ven đường. |
| G5 | Mật độ giao thông cao, nhiều ô tô và xe hai bánh, bổ sung tốt sự đông đúc còn thiếu ở CARLA. | Góc nhìn cao từ trên xuống, lệch yêu cầu dashcam. Nhiều xe/người bị lặp, dính hoặc biến dạng, phối cảnh và kích thước thiếu nhất quán. Cần sinh lại với camera ở tầm kính lái. |

Lô hiện tại đủ số lượng và đủ 5 nhóm theo tên file, nhưng chưa phải mọi ảnh đều đạt đầy đủ nội dung kịch bản. Việc giữ cả 25 ảnh chưa thay thế cho bước lọc chất lượng; ưu tiên thay ảnh lệch góc nhìn ở G5 và ảnh thiếu tình huống chính ở G1/G2.

## Kiểm tra nhãn

XML đọc được, có đủ **25 mục ảnh**, tên file và kích thước khớp toàn bộ 25 PNG. Có **168 box**, tất cả có tọa độ hợp lệ, diện tích dương và nằm trong ảnh.

| Nhóm | Số ảnh | `person` | `car` | `bus` | Tổng box |
|---|---:|---:|---:|---:|---:|
| G1 | 5 | 9 | 10 | 1 | 20 |
| G2 | 5 | 13 | 9 | 0 | 22 |
| G3 | 5 | 13 | 1 | 0 | 14 |
| G4 | 5 | 1 | 2 | 1 | 4 |
| G5 | 5 | 25 | 83 | 0 | 108 |
| **Tổng** | **25** | **61** | **105** | **2** | **168** |

Tên lớp xuất từ CVAT ban đầu là `Person`, `Car`, `Bus`; đã chuẩn hóa thành `person`, `car`, `bus` theo đề. Việc kiểm tra cấu trúc không có nghĩa mọi box đều đúng về nội dung. Qua xem ảnh có chồng box, còn các điểm cần rà:

- **Thiếu nhãn người lái xe hai bánh:** thấy rõ nhất ở G5, đặc biệt `g5_00.png`–`g5_03.png`. Theo đề, người lái vẫn thuộc `person` dù không gán nhãn chiếc xe máy/xe đạp. Cần rà ở độ phân giải gốc, bổ sung người đủ lớn và box sát phần người nhìn thấy.
- **Che khuất:** toàn bộ 168 box đang có `occluded=0`. Cảnh đông và xe chồng nhau ở G5 có đối tượng bị che một phần, cần kiểm tra và bật cờ tương ứng.
- **Box nhỏ cần xem xét lọc:** `g1_02.png` có một `car` 26 × 18 px; `g2_01.png` có một `person` 11 × 43 px; `g2_02.png` có một `person` 18 × 64 px; `g3_03.png` có một `person` 14 × 26 px. Đây là các box có ít nhất một chiều dưới khoảng 20 px, cần đối chiếu quy tắc bỏ vật quá nhỏ của bài.
- **Bốn ảnh không có box:** `g2_03.png`, `g2_04.png`, `g4_01.png`, `g4_04.png`. Hai ảnh G4 chủ yếu là cảnh nền; ảnh G2 nhòe nên cần kiểm tra lại vật thể đủ lớn trước khi kết luận là ảnh nền hợp lệ.
- **Phân biệt xe van và xe buýt:** cần rà nhất quán ở G1/G4 theo hình dạng, công năng thể hiện và quy định `car` gồm xe van; không suy ra lớp chỉ từ việc prompt có từ “bus”.

Các vấn đề hình học đã được kiểm tra tự động; những điểm nội dung trên là hạn chế còn tồn tại, chưa được coi là đã sửa trong nhãn.

## Lỗi thường gặp và hướng cải thiện

Lỗi thường gặp gồm chữ biển hiệu/biển số không đọc được, người và phương tiện biến dạng, chi tiết lặp trong đám đông, nhòe quá mức, góc máy lệch dashcam và mô hình bỏ qua quan hệ không gian trong prompt. G1 cho thấy có trẻ và xe trong ảnh chưa đủ để biểu diễn đúng hành động “bước ra từ sau xe buýt”.

Lần sinh tiếp theo nên mô tả rõ camera gắn ở kính lái, cao khoảng 1,6 m; chia nhỏ yêu cầu về vị trí trẻ và xe buýt; sinh nhiều ứng viên hơn số cần giữ. Với G5, giảm độ phức tạp của đám đông và loại góc nhìn từ trên cao. Lưu seed, phiên bản thư viện và tham số suy luận cho từng ảnh để dễ tái lập. Sau khi chốt ảnh mới rà box, lớp và che khuất; nếu thay danh sách ảnh cần cập nhật XML tương ứng.

## So sánh với CARLA

Ảnh AI bổ sung bối cảnh gợi Việt Nam qua nhà phố, ngõ hẹp, dây điện, biển hiệu và xe hai bánh. Lô có đường ướt phản chiếu rõ, sương dày và giao thông đông hơn những cảnh CARLA được nhận xét trong `carla_review.md`, giúp mở rộng thời tiết, nền cảnh và mật độ đối tượng.

CARLA có lợi thế về điều khiển vị trí camera, vật thể, thời tiết và xuất nhãn mô phỏng như instance mask, lớp, box và visibility. AI có thể tạo cảnh đa dạng nhưng không bảo đảm hình học, quan hệ che khuất hay hành vi đúng prompt; cần gán nhãn và kiểm tra thủ công. Các góc nhìn cao ở G5 và hành động chưa đạt ở G1 cho thấy ảnh AI chỉ nên được bổ sung sau bước lọc chất lượng, không mặc định thay thế dữ liệu mô phỏng.
