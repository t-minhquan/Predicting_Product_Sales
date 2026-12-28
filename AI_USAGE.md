# Sử dụng AI

## Công cụ và mục đích

Codex hỗ trợ khởi tạo Predicting Product Sales theo PDF và bộ quy tắc Classifying_Spam_Email. Không yêu cầu thành viên cài skill hoặc công cụ AI cụ thể.

## Phần người dùng xác nhận

Người dùng cung cấp đường dẫn dự án nguồn và PDF trong docs; chốt rule/template, pipeline, folder/notebook khung, chưa code preparation. Giữ 7 vai trò, chưa gán tên hoặc deadline. Chưa có thông tin về đóng góp triển khai của thành viên.

## Thành phần AI hỗ trợ

- Điều chỉnh 7 rule và 10 template cho hồi quy doanh số; AGENTS.md ở root làm nguồn quy tắc chính.
- Viết pipeline theo PDF, chống leakage, phân công và điều kiện bàn giao.
- Tạo thư mục, notebook chỉ Markdown, README và .gitignore; không sao chép dữ liệu/kết quả nguồn.

## Kiểm chứng

Đã kiểm tra 7 rule/10 template, các thư mục khung, liên kết nội bộ, JSON và schema notebook bằng nbformat. Notebook chỉ có 12 cell Markdown, không có output hoặc logic giả. Rà nội dung để bỏ quy tắc và metric phân loại; chỉ giữ tên dự án nguồn để ghi xuất xứ.

Kiểm tra UTF-8 để giữ dấu tiếng Việt sau khi phát hiện và sửa lỗi encoding khi ghi qua PowerShell. PDF giữ nguyên SHA-256 trước/sau: C381BC14041B6E4773020D093D2DC08A21A2107B0476D7A0290925F2FD99A707. Không sửa dự án nguồn.

## Giới hạn

Chưa có dataset; chưa viết/chạy preparation, EDA, train, predict hoặc deployment. Chưa cài dependency, khởi tạo Git hoặc xác minh nguồn/license dataset. Không ghi metric, đóng góp thành viên hay mốc kỹ thuật là đã hoàn thành.
