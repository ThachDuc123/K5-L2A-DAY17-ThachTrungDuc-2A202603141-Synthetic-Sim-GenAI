# Báo cáo ảnh sinh bằng trí tuệ nhân tạo

## Bộ ảnh và nguồn gốc

- Theo xác nhận của người học, ảnh được tạo bằng Gemini theo bộ câu lệnh do trợ lý chuẩn bị. Tệp ảnh không lưu phiên bản Gemini, mã khởi tạo ngẫu nhiên hay nhật ký riêng cho từng lần tạo.
- Có 24 ảnh: 20 ảnh thuộc năm nhóm bắt buộc G1–G5, mỗi nhóm 4 ảnh; thêm 4 ảnh ổ gà bổ sung thuộc G6. Giữ lại cả 24 ảnh, loại 0 ảnh.
- Bốn ảnh G6 có tên pothole_01_urban_day.png, pothole_02_after_rain.png, pothole_03_suburban_road.png và pothole_04_night_headlights.png. Nhóm này bổ sung tình huống mặt đường hư hỏng; câu lệnh riêng dùng để tạo G6 không có trong nhật ký câu lệnh ban đầu.

## Các câu lệnh đã dùng

Các câu lệnh dưới đây là bản dịch tiếng Việt của 20 câu lệnh tiếng Anh đã chuẩn bị cho G1–G5. Cả bộ đều yêu cầu ảnh ngang tỷ lệ 16:9, góc nhìn camera hành trình đặt trong xe, hình thể tự nhiên, không chữ, không hình mờ và không logo.

### G1 — Trẻ em xuất hiện từ sau xe buýt

1. Trẻ em thận trọng bước ra từ sau xe buýt thành phố đang đỗ trên phố dân cư yên tĩnh ở Việt Nam; ban ngày, góc nhìn người lái, thấy rõ toàn thân.
2. Học sinh nhỏ xuất hiện từ phía sau xe buýt đỗ trên con phố Việt Nam rợp cây; ban ngày, góc nhìn camera hành trình, thấy rõ người đi bộ.
3. Trẻ em bắt đầu bước từ sau xe buýt đứng yên vào ngõ dân cư Việt Nam; ban ngày, ảnh chân thực, xe buýt che khuất một phần người.
4. Đường khu dân cư Việt Nam có xe buýt đỗ và trẻ em vừa xuất hiện cạnh đầu xe; ánh sáng ban ngày, ảnh chân thực từ camera hành trình.

### G2 — Đêm mưa, người đi bộ băng qua đường

1. Phố Hà Nội ban đêm mưa lớn, người đi bộ băng qua trước xe buýt, mặt đường ướt phản chiếu đèn, ảnh camera hành trình chân thực.
2. Đường đô thị Việt Nam ban đêm mưa to, người đi bộ băng giữa các ô tô gần xe buýt; có giọt mưa trên kính và phản xạ trên đường.
3. Phố Việt Nam tối trời mưa lớn, người bước qua làn xe trước xe buýt; giao thông và ánh đèn phản chiếu tự nhiên.
4. Ngã tư Hà Nội đêm mưa, người băng qua trước xe buýt, ô tô chạy chậm và mặt đường ướt; ảnh chân thực từ góc camera trên xe.

### G3 — Ngõ hẹp ban ngày

1. Ngõ hẹp Việt Nam ban ngày, ô tô đỗ dọc hai bên, nhiều người đi bộ, chi tiết phố chân thực, góc camera hành trình.
2. Góc nhìn camera trên xe đi vào ngõ Hà Nội chật hẹp, có ô tô đỗ và người qua lại, ban ngày, bối cảnh khu dân cư đông đúc.
3. Ngõ dân cư Việt Nam có đường hẹp, ô tô đỗ và hai người đi gần lề; ảnh ban ngày chân thực.
4. Ảnh camera hành trình ban ngày trong ngõ hẹp Việt Nam, người đi bộ cạnh ô tô đỗ, nhiều kiểu mặt tiền và chi tiết đường phố.

### G4 — Sương mù hoặc ngược sáng

1. Đường Việt Nam có sương mù dày buổi sáng, phía trước có xe buýt và ô tô, một người đứng ven đường, tầm nhìn thấp.
2. Nắng thấp chiếu ngược trên đường Việt Nam, phía trước có xe buýt và ô tô, người đi bộ bên lề, lóa sáng tự nhiên từ camera hành trình.
3. Đường ngoại ô Việt Nam mù sương, xe buýt chỉ hiện một phần phía trước, có ô tô và người đi bộ ven đường.
4. Đường Việt Nam lúc bình minh có sương và ánh ngược sáng mạnh, xe buýt, ô tô và người bên lề; ảnh camera hành trình chân thực.

### G5 — Đường đông giờ cao điểm

1. Phố đô thị Việt Nam đông giờ cao điểm, có xe buýt, ô tô và người đi bộ; mật độ giao thông chân thực, góc camera hành trình rộng.
2. Đường Thành phố Hồ Chí Minh đông vào giờ tan tầm, nhiều xe buýt, ô tô và người đi bộ gần lề; ảnh camera hành trình chân thực.
3. Giao thông Hà Nội dày đặc giờ cao điểm, xe buýt, ô tô và người đi bộ băng giữa các làn; ánh sáng ban ngày tự nhiên.
4. Đại lộ Việt Nam vào giờ cao điểm, nhiều xe buýt và ô tô cùng người đi bộ ven đường; ảnh camera hành trình chân thực.

## Rà soát chất lượng ảnh

20 ảnh G1–G5 đều phù hợp với chủ đề nhóm, có biến thiên về thời tiết, độ rộng đường, mật độ xe và khoảng cách người. Bốn ảnh G6 mở rộng sang đường có ổ gà vào ban ngày, sau mưa, ngoại ô và ban đêm. Không ảnh nào bị loại do biến dạng nghiêm trọng hoặc sai hoàn toàn bối cảnh. Một số biển hiệu và chữ trên xe có nét giả, khó đọc; vài ảnh có đốm sáng hình sao không tự nhiên. Cảnh G5 rất đông nên người và xe ở xa nhỏ, khó khoanh sát.

## Nhãn khung giới hạn

Tệp ai_images/boxes.xml có nhãn theo định dạng CVAT phiên bản 1.1 cho đủ 24 ảnh. Tổng cộng có 426 khung giới hạn: 286 person, 99 car và 41 bus. Xe máy và xe đạp không gán vào lớp car; xe tải được gộp vào car theo quy ước của bài.

Ban đầu dùng Ultralytics YOLOv8m với các lớp COCO person, car, bus và truck; các phát hiện truck được quy về car. Sau đó mình rà ảnh phủ theo từng ảnh và chỉnh các lỗi rõ ràng: bỏ 79 phát hiện nhỏ hơn 20 điểm ảnh, loại 16 trường hợp xe máy hoặc vùng taplo bị nhầm là car, bỏ 1 phát hiện person giả trên taplo, gộp/siết hai khung giới hạn của xe thật. Các vật thể chạm mép ảnh được đánh dấu bị cắt cụt. Tệp XML đã được bộ đọc nhãn của dự án nạp lại thành công.

Tệp out/label_ai.html mở trình gán nhãn với kết quả hiện tại để xem hoặc chỉnh tiếp. Nhóm G5 đông và có nhiều vật thể nhỏ; các khung giới hạn ở xa cần được xem kỹ nếu dùng làm nhãn chuẩn huấn luyện.

## Lỗi ảnh quan sát được

Một số biển hiệu và chữ trên xe sai nét hoặc khó đọc; có đốm sáng hình sao; xe máy dễ bị nhầm thành ô tô ở cảnh đông. Bộ phát hiện cũng từng khoanh vùng taplo như ô tô và bỏ sót loại xe tải cho đến khi đối chiếu riêng. Đây là các lỗi đã gặp khi rà bộ ảnh và nhãn này.

## So sánh với CARLA

Ảnh Gemini bổ sung mưa và phản xạ đường ướt ở G2, sương/ngược sáng ở G4, ngõ hẹp ở G3, giao thông đông ở G5 và ổ gà ở G6. Lô CARLA có nhãn mô phỏng đi kèm cảnh nên dễ đối chiếu với mặt nạ; ảnh Gemini có bối cảnh đa dạng hơn nhưng chữ, hình thể và vị trí vật thể có thể thiếu nhất quán. Khung giới hạn trong XML được máy đề xuất rồi rà và chỉnh bằng mắt, vì vậy cần kiểm tra kỹ hơn nhãn mô phỏng của CARLA.
