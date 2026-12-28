# Gợi ý cấu trúc dự án

Tuân theo [quy tắc chung](../../AGENTS.md). Đây là khung đã chốt; không thêm tầng khi chưa cần.

- datasets/: dữ liệu nguồn và dẫn xuất lưu riêng; không ghi đè bản gốc.
- docs/: PDF và tài liệu; pipeline ghi thiết kế và điều kiện bàn giao.
- notebook/: gọi module, trình bày kết quả và giải thích ngắn.
- src/: module khi có logic thực tế.
- tests/: kiểm tra logic đáng kể khi triển khai.
- reports/: kết quả đã chạy; hiện chưa có artifact.
- agents/: rule và template tùy chọn; AGENTS.md ở root là nguồn quy tắc chính.
- README.md và AI_USAGE.md: cách sử dụng, trạng thái và hỗ trợ AI.

Thư mục rỗng dùng .gitkeep. Chỉ thêm requirements.txt khi có phụ thuộc thực sự cần; không tạo module rỗng theo heading hoặc cấu trúc nhiều track/configs/experiments.
