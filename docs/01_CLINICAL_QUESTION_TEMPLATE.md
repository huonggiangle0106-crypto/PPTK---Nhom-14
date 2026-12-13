# 01. Câu hỏi lâm sàng

| Nội dung | Thông tin |
|---|---|
| Đề tài | Ứng dụng hồi quy logistic nhị phân để dự đoán nguy cơ đột quỵ dựa trên các yếu tố lâm sàng |
| Nhóm thực hiện | Nhóm 14 |
| Chuẩn đầu ra | CLO1 |
| Thiết kế nghiên cứu | Nghiên cứu cắt ngang, phân tích dữ liệu thứ cấp |

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Đột quỵ (stroke) là một trong những nguyên nhân gây tử vong và tàn phế hàng đầu trên toàn cầu với khoảng 12,2 triệu ca mắc mới và 6,5 triệu ca tử vong mỗi năm (WSO 2022); tại Việt Nam ghi nhận khoảng 200.000 ca mắc mới mỗi năm (~550 ca/ngày). Trong thực hành sàng lọc cộng đồng và tuyến y tế cơ sở, việc nhận diện sớm các cá nhân có nguy cơ cao dựa trên các chỉ số nhân trắc, tiền sử bệnh lý và sinh hóa cơ bản đóng vai trò then chốt trong dự phòng biến cố mạch máu não cấp tính.

Về mặt phương pháp luận, phần lớn các nghiên cứu sử dụng Hồi quy Logistic trên dữ liệu lâm sàng hiện nay chỉ đưa biến tuổi và các yếu tố chuyển hóa (như đường huyết, tăng huyết áp) vào mô hình dưới dạng tác động tuyến tính độc lập, bỏ qua sự cộng hưởng phi tuyến theo từng giai đoạn tuổi. Bên cạnh đó, nhiều nghiên cứu gặp hiện tượng mất cân bằng dữ liệu nghiêm trọng (tỷ lệ đột quỵ chỉ chiếm ~4,87%), dễ rơi vào rò rỉ dữ liệu (data leakage) hoặc thổi phồng xác suất dự báo khi áp dụng kỹ thuật lấy mẫu quá mức (SMOTE), đồng thời thiếu công cụ lượng hóa trực quan (Toán đồ Nomogram) và đánh giá lợi ích quyết định lâm sàng (DCA).

**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

- **Bác sĩ và nhân viên y tế tuyến cơ sở:** Có thêm công cụ lượng hóa nguy cơ minh bạchdựa trên các thông tin hỏi bệnh và xét nghiệm cơ bản mà không cần hạ tầng phần mềm phức tạp hay chẩn đoán hình ảnh chuyên sâu.
- **Người bệnh và cộng đồng:** Hưởng lợi từ việc phát hiện sớm nhóm nguy cơ cao để tư vấn thay đổi lối sống.
- **Nhóm nghiên cứu và sinh viên ngành Kỹ thuật Y sinh / Khoa học Dữ liệu:** Nắm vững quy trình phát triển và kiểm định nội bộ mô hình dự đoán lâm sàng chuẩn mực, tái lập và minh bạch.

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

- **Đối tượng:** $N = 5.110$ hồ sơ cá nhân trong tập dữ liệu lâm sàng mở *Stroke Prediction Dataset*.
- **Tiêu chí chọn:** Toàn bộ 5.110 đối tượng nghiên cứu đầy đủ thông tin biến kết cục đột quỵ và các đặc trưng nhân khẩu học, tiền sử bệnh lý, chỉ số nhân trắc.
- **Tiêu chí loại:** Loại bỏ cột định danh hành chính do không mang giá trị sinh lý bệnh. Không loại bỏ các bản ghi khuyết thiếu chỉ số bmi mà giữ lại để xử lý nhằm bảo toàn cỡ mẫu.

**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

- **Khung áp dụng:** PECO (Nghiên cứu quan sát cắt ngang).
- **Các yếu tố phơi nhiễm (Exposure):** Nhóm yếu tố nhân khẩu học và bệnh lý nền lâm sàng, trọng tâm là sự phân tầng độ tuổi (4 nhóm: `< 50` tuổi, `50–59` tuổi, `60–69` tuổi, `≥ 70` tuổi), tiền sử tăng huyết áp , tiền sử bệnh tim,, chỉ số khối cơ thể (`bmi`), tình trạng hút thuốc giữa nhóm tuổi với tăng huyết áp và đường huyết (`Nhóm tuổi × Tăng huyết áp`, `Nhóm tuổi × Đường huyết`).

**So sánh** (nhóm hoặc phương pháp tham chiếu)

- **Nhóm tham chiếu lâm sàng:** Nhóm không mắc biến cố đột quỵ  và nhóm tuổi tham chiếu cơ sở  trong mô hình hồi quy.
- **Phương pháp đối chiếu:** So sánh hiệu năng phân loại và độ hiệu chuẩn xác suất của mô hình Hồi quy Logistic chuẩn hóa LASSO  kết hợp phân tầng tuổi, biến tương tác và SMOTE  với: mô hình gốc không sử dụng SMOTE, mô hình sử dụng trọng số lớp , và ngưỡng phân loại mặc định 

**Kết cục** (biến đo, đơn vị, thời điểm)

- **Kết cục chính:** Trạng thái mắc đột quỵ (`stroke`: biến nhị phân, 1 = Có đột quỵ, 0 = Không đột quỵ) được ghi nhận tại thời điểm cắt ngang của bộ dữ liệu.
- **Các chỉ số đánh giá mô hình:** Tỷ suất chênh, diện tích dưới đường cong ROC , độ nhạy , độ đặc hiệu , giá trị tiên đoán âm tính, chỉ số hiệu chuẩn xác suất ) và lợi ích ròng  trên đường cong DCA) đánh giá trên tập kiểm tra độc lập 
**Câu hỏi nghiên cứu** (một câu hỏi chính)

Trên quần thể $5.110$ hồ sơ lâm sàng, mô hình Hồi quy Logistic nhị phân chuẩn hóa LASSO tích hợp phân tầng nhóm tuổi và các biến tương tác với yếu tố nguy cơ thường quy có xác định được mối liên quan cộng hưởng có ý nghĩa thống kê với tình trạng đột quỵ và đạt năng lực phân biệt tốt trên tập kiểm tra độc lập hay không?

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

- **Giả thuyết không (H0):** Các yếu tố nguy cơ lâm sàng (nhóm tuổi, tăng huyết áp, đường huyết, bệnh tim) và các số hạng tương tác giữa nhóm tuổi với tăng huyết áp/đường huyết không có mối liên quan có ý nghĩa thống kê với tình trạng đột quỵ
- **Giả thuyết đối (Ha):** Tồn tại ít nhất một yếu tố nguy cơ lâm sàng hoặc số hạng tương tác theo nhóm tuổi có mối liên quan có ý nghĩa thống kê với tình trạng đột quỵ.

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

- **Giá trị ứng dụng:** Cung cấp một khung mô hình minh bạch ("hộp trắng") quy đổi được thành Toán đồ cầm tay (Nomogram), hỗ trợ sàng lọc nhanh nhóm nguy cơ cao tại tuyến cơ sở và giảm đáng kể số ca báo động giả so với ngưỡng phân loại mặc định.
- **Giới hạn phạm vi:** Do thiết kế nghiên cứu mang tính quan sát cắt ngang hồi cứu trên dữ liệu mở giáo dục , kết quả dừng lại ở mức lượng hóa mối liên quan cắt ngang và mô phỏng công cụ hỗ trợ quyết định lâm sàng.
