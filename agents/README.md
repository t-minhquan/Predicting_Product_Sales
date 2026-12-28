# Quy tắc và template dự án

[AGENTS.md ở root](../AGENTS.md) là nguồn quy tắc chính cho nhóm và AI. Bộ này được điều chỉnh từ Classifying_Spam_Email cho hồi quy doanh số; không yêu cầu cài skill hoặc công cụ AI cụ thể.

## Rule

- [Cách AI làm việc](rules/AGENT_AI.md)
- [Kiểm tra trước khi sửa](rules/CODEBASE_AUDIT.md)
- [Commit](rules/COMMIT_CONVENTION.md)
- [Markdown](rules/MD_CONVENTION.md)
- [Đặt tên](rules/NAMING_CONVENTION.md)
- [Notebook](rules/NOTEBOOK_HEADER_CONVENTION.md)
- [Báo cáo kết quả](rules/RESULTS_REPORTING.md)

## Template tùy chọn

| Khi cần | Template |
| --- | --- |
| Kiểm tra luồng | [Smoke test](templates/SMOKE_TEST_CHECKLIST.md) |
| Tổ chức thư mục | [Cấu trúc](templates/CREATE_FOLDER_STRUCTURE_TEMPLATE.md) |
| Ghi lỗi | [Bug](templates/BUG_TEMPLATE.md) |
| Audit được yêu cầu | [Audit](templates/CODEBASE_AUDIT_TEMPLATE.md) |
| Quyết định quan trọng | [Decision](templates/DECISION_LOG_TEMPLATE.md) |
| So sánh thử nghiệm | [Experiment](templates/EXPERIMENT_TEMPLATE.md) |
| Giải thích công đoạn | [Phase](templates/PHASE_DOC_TEMPLATE.md) |
| Bàn giao tiến độ | [Progress](templates/PROGRESS_STATUS_TEMPLATE.md) |
| Kế hoạch | [Roadmap](templates/PROJECT_ROADMAP_TEMPLATE.md) |
| Ghi nguồn | [Reference](templates/REFERENCE_TEMPLATE.md) |

Chỉ dùng khi cần, không tạo đủ mọi loại báo cáo. Không bắt buộc audit toàn repo, header nhiều trường, nhật ký từng commit hoặc cấu trúc configs/experiments. Không sao chép lịch, tên thành viên, dữ liệu hay kết quả từ dự án nguồn.
