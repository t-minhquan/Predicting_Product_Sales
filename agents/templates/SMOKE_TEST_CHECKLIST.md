# Kiểm tra nhanh luồng dự đoán doanh số

Mẫu cho lúc triển khai xử lý/mô hình, theo [quy tắc chung](../../AGENTS.md). Hiện chưa có code để chạy checklist này.

- [ ] Đọc được dữ liệu từ root, đúng schema và định nghĩa/đơn vị target đã chốt.
- [ ] Kiểm tra thiếu, trùng, giá trị sai; dữ liệu gốc không đổi.
- [ ] Split phù hợp thời gian/nhóm/giả định độc lập; không trùng bản ghi do nhập liệu giữa các tập.
- [ ] EDA train có kết luận; không dùng test thiết kế preprocessing/features.
- [ ] Imputation/encoding/scaling/ngưỡng outlier chỉ fit train; category mới và đầu vào sai có xử lý rõ.
- [ ] Đặc trưng lịch sử không chứa tương lai hoặc target cần dự đoán.
- [ ] Dự đoán hữu hạn, đúng số dòng; có MSE/MAE/RMSE tách validation/test.
- [ ] Lưu/load Pipeline tin cậy cho cùng kết quả, không fit lại khi predict.
- [ ] Restart Kernel và Run All chạy lại được; ghi môi trường và kết quả thực tế.

Sửa tài liệu chỉ cần kiểm tra nội dung và liên kết; không tạo test mô hình giả.
