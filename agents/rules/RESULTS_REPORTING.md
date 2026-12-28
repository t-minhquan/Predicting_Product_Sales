# Báo cáo kết quả

Tuân theo [quy tắc chung](../../AGENTS.md).

- Ghi dataset, đơn vị quan sát, định nghĩa/đơn vị target, kỳ dự đoán, cách split, seed nếu có và cấu hình thực tế.
- Báo MSE, MAE, RMSE riêng validation/test; chọn bằng RMSE validation. MAE/RMSE cùng đơn vị target, MSE có đơn vị bình phương.
- Phân biệt baseline, thay đổi đặc trưng và tuning; giữ cùng tập đánh giá để so sánh. Không chọn lại cấu hình theo test cuối.
- Phân tích residual và lỗi theo nhóm/thời gian khi dữ liệu hỗ trợ; không suy rộng hiệu quả kinh doanh khi chưa kiểm chứng.
- Ghi cách chạy lại, môi trường và giới hạn; không bịa số liệu, tác giả hoặc thời gian.
- Không bắt buộc GPU, GFLOPs, run registry hoặc báo cáo riêng cho từng con số.
