# Thí nghiệm: <mục tiêu>

Mẫu tùy chọn theo [quy tắc báo cáo](../rules/RESULTS_REPORTING.md).

- Câu hỏi: <điều muốn kiểm tra>
- Baseline: <Linear Regression hoặc mô hình thực sự có>
- Thay đổi: <đặc trưng hoặc tham số đã chốt>
- Giữ nguyên: <dữ liệu, split, cách đánh giá và thiết lập khác>
- Thiết lập: <target, kỳ dự đoán, split, seed nếu có, preprocessing và model>
- Chống leakage: <fit train, lịch sử chỉ đến lúc dự đoán, không chọn bằng test>

| Cấu hình | Tập đánh giá | MSE | MAE | RMSE |
| --- | --- | --- | --- | --- |
| <cấu hình thực tế> | <validation/test> | <chưa đo> | <chưa đo> | <chưa đo> |

- Đơn vị target: <đơn vị thực tế; MSE dùng đơn vị bình phương>
- Phân tích lỗi: <residual, nhóm hoặc thời gian nếu có>
- Chạy lại: <lệnh hoặc cell thực tế>
- Kết luận và giới hạn: <dựa trên kết quả thực sự có>

Không dùng số liệu minh họa làm kết quả; tuning bằng validation hoặc CV phù hợp trên train, không dùng test cuối.
