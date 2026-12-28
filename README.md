# Predicting Product Sales

Dự đoán doanh số sản phẩm theo [đề bài PDF](docs/ML%20project_%20Predicting%20Product%20Sales.pdf).

Đã có quy tắc, pipeline và khung thư mục/notebook. **Chưa có dataset, code xử lý, dependency được chốt hoặc kết quả mô hình.**

## Tài liệu chính

- [Quy tắc nhóm và AI](AGENTS.md), [rule và template](agents/README.md).
- [Pipeline, 7 vai trò và điều kiện bàn giao](docs/PIPELINE.md).
- [Notebook khung](notebook/predicting_product_sales.ipynb).
- [Hỗ trợ AI và kiểm chứng](AI_USAGE.md).

## Luồng dự kiến

Collect → kiểm tra đầu vào → split → EDA train → preprocessing → feature engineering → baseline/so sánh/tuning → chọn bằng validation → test cuối → lưu/load và predict mới.

Linear Regression baseline; so sánh Decision Tree, Random Forest, Gradient Boosting. Chọn bằng RMSE validation, báo MAE/MSE. Dự đoán tương lai phải chia theo thời gian; chưa mặc định random split khi chưa có dữ liệu.

## Cấu trúc

```text
AGENTS.md       Quy tắc chính
agents/         7 rule, 10 template tùy chọn
datasets/       Nguồn và dữ liệu dẫn xuất lưu riêng; hiện rỗng
docs/           PDF và pipeline
notebook/       Notebook khung, chưa code/output
src/            Dành cho module khi triển khai
tests/          Dành cho kiểm tra logic khi triển khai
reports/        Dành cho kết quả đã chạy; hiện rỗng
AI_USAGE.md     Phần AI hỗ trợ và kiểm chứng
```

## Sử dụng và bước tiếp theo

Đọc pipeline, mở notebook bằng Jupyter/VS Code sẵn có để xem bố cục. Chưa cần cài thư viện, chưa có lệnh train/predict hoặc test suite. Không ghi đè PDF/dữ liệu nguồn. Chưa khởi tạo Git hoặc tạo requirements.txt.

Tiếp theo: chọn dataset, chốt nguồn/quyền sử dụng, schema, đơn vị quan sát, định nghĩa/đơn vị target và kỳ dự đoán. Sau đó chốt split và triển khai preparation. TV1–TV7 chưa gán tên hoặc deadline.

## Kiểm chứng và giới hạn

Đã kiểm tra liên kết nội bộ, 7 rule/10 template, schema notebook và nội dung còn sót của bài toán nguồn; SHA-256 PDF giữ nguyên. Chi tiết trong AI_USAGE.md. Chưa chạy preparation, EDA, train hoặc deploy; production cần môi trường đích.
