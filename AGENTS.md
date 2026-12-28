# Quy tắc làm việc chung

Áp dụng cho thành viên và AI hỗ trợ Predicting Product Sales. Đây là nguồn quy tắc chính; [chỉ mục agents](agents/README.md) dẫn đến rule/template liên quan. Yêu cầu rõ ràng của người dùng được ưu tiên khi có mâu thuẫn.

## Mục tiêu và phạm vi

- Bám [đề bài PDF](docs/ML%20project_%20Predicting%20Product%20Sales.pdf) và [pipeline](docs/PIPELINE.md): dự đoán doanh số sản phẩm, target dạng số.
- Làm phần tối thiểu đáp ứng đầy đủ yêu cầu, dễ hiểu, chạy lại và trình bày. Không tự đặt ngưỡng điểm, hạn nộp hoặc mở rộng kiến trúc.
- Hỏi khi thiếu thông tin làm thay đổi hướng bài; tự xử lý chi tiết thông thường trong phạm vi đã chốt.
- Hiện chỉ có khung dự án và thiết kế; chưa có dataset, code preparation hoặc kết quả mô hình.

## Code và tổ chức

- Đọc code liên quan và tìm nơi sử dụng trước khi sửa; tận dụng helper, thư viện và cách tổ chức đang có.
- Tên biến/hàm dùng tiếng Anh; giải thích, Markdown và trao đổi dùng tiếng Việt.
- Module trong src thực hiện xử lý; notebook gọi module, hiển thị kết quả và giải thích ngắn. Kết luận dài đặt trong docs. Không tạo module cho heading văn bản, không đọc dữ liệu hoặc train ngay khi import.
- Giữ validation tại đầu vào và xử lý lỗi cần thiết; không đổi sự đơn giản lấy kết quả sai hoặc mất dữ liệu.
- Không ghi đè công việc của người khác. Không đưa token, mật khẩu, thông tin định danh khách hàng hoặc dữ liệu nhạy cảm vào Git, notebook output hay báo cáo.

## Dữ liệu và chống leakage

- Giữ nguyên dữ liệu gốc trong datasets, lưu dữ liệu dẫn xuất riêng. Ghi nguồn, quyền sử dụng và tình trạng xác minh trung thực.
- Trước triển khai phải chốt dataset, đơn vị quan sát, định nghĩa/đơn vị target và kỳ dự đoán; không tự coi sales là doanh thu hay số lượng.
- Kiểm tra schema, kiểu dữ liệu, target thiếu/không hữu hạn, thiếu và trùng trước split. Không tự điền target thiếu hoặc coi doanh số âm là sai khi chưa hiểu hoàn trả.
- Phân biệt trùng do nhập liệu với giao dịch lặp hợp lệ; xác định khóa theo dữ liệu thật và báo ảnh hưởng xử lý.
- Dự đoán tương lai phải chia theo thời gian, giữ nguyên kỳ tại ranh giới. Chỉ random split khi giả định độc lập phù hợp; xét group split theo mục tiêu tổng quát hóa.
- Split trước EDA chi tiết và preprocessing học từ dữ liệu. EDA trên train phải kết luận vấn đề, hướng xử lý, đặc trưng đề xuất và giới hạn.
- Imputation, encoding, scaling và ngưỡng outlier chỉ fit train; validation/test và đầu vào mới dùng cùng biến đổi đã fit. Cross-validation phải fit lại trong từng fold train.
- Không xóa doanh số cao chỉ vì là outlier. Lịch sử mua, popularity, giá trị khách hàng và mùa vụ chỉ dùng thông tin có sẵn lúc dự đoán; không dùng target hoặc tương lai làm đầu vào.

## Mô hình, đánh giá và bàn giao

- Baseline Linear Regression; so sánh Decision Tree, Random Forest, Gradient Boosting và tuning theo pipeline. Không bắt buộc ensemble hoặc mọi thuật toán bổ sung.
- Chọn bằng RMSE validation, báo MAE/MSE cùng đơn vị, cách tính và tập đánh giá. Nếu kết quả ngang nhau, ưu tiên phương án đơn giản hơn.
- Test giữ riêng đến khi chốt toàn bộ phương án; không dùng để tuning/thiết kế đặc trưng. Chưa tự refit train + validation trước đánh giá cuối.
- Lưu preprocessing cần thiết và regressor trong Pipeline; chỉ load artifact tin cậy. Predict không fit lại; kiểm tra schema, kiểu dữ liệu và kết quả hữu hạn.
- Bàn giao có lưu/load, dự đoán mới và hướng dẫn tích hợp. Production, giám sát và giao diện cần chốt môi trường sau; không ghi demo cục bộ là production.
- ARIMA/Prophet chỉ cân nhắc khi bài toán thời gian phù hợp; recommendation là hướng khác, chưa triển khai.

## Kiểm chứng và quyền thao tác

- Logic mới đáng kể cần một kiểm tra nhỏ có ý nghĩa; sửa tài liệu kiểm tra nội dung và liên kết, không thêm test code hình thức.
- Thay đổi luồng dữ liệu/mô hình phải chạy lại từ đầu; notebook Restart Kernel và Run All. Ghi cách chạy, môi trường, kết quả thực tế và phần chưa kiểm tra.
- Không bịa kết quả hoặc đóng góp thành viên. Cập nhật [AI_USAGE.md](AI_USAGE.md) cho thay đổi đáng kể có AI hỗ trợ.
- Không ghi đè/xóa dữ liệu gốc, thêm thư viện, đổi hướng bài, commit, push hoặc xuất bản khi chưa có quyền cho chính thao tác đó. Yêu cầu rõ ràng trong phiên được tính là cho phép, không hỏi lại quyền đã có.
