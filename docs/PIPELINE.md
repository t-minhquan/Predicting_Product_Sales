# Pipeline dự đoán doanh số sản phẩm — 7 vai trò

Thiết kế theo [PDF](ML%20project_%20Predicting%20Product%20Sales.pdf) và [quy tắc dự án](../AGENTS.md). Chưa có dataset hoặc kết quả thực nghiệm; các bước bên dưới là kế hoạch.

## 1. Mục tiêu và yêu cầu PDF

Dự đoán product sales, target dạng số, hỗ trợ tồn kho và marketing. Khi chọn dataset phải chốt sales là số lượng hay doanh thu, đơn vị quan sát và kỳ dự đoán.

| Nội dung PDF | Thực hiện trong pipeline |
| --- | --- |
| Data Preparation | Kiểm tra đầu vào, split, EDA train, xử lý thiếu/outlier, mã hóa biến phân loại |
| Feature Engineering | Popularity, giá trị khách hàng, mùa vụ khi dữ liệu hỗ trợ và có sẵn lúc dự đoán |
| Model Selection | Linear Regression, Decision Tree, Random Forest, Gradient Boosting; so sánh và tuning |
| Model Training | Fit preprocessing/model trên train; chọn bằng validation |
| Model Evaluation | MSE, MAE, RMSE trên test cuối; phân tích lỗi và giới hạn |
| Model Deployment | Lưu/load, predict kịch bản mới và hướng dẫn tích hợp; production cần môi trường đích |
| Additional Considerations | Xét yếu tố thời gian; ARIMA/Prophet và recommendation chưa triển khai |
| Chọn dữ liệu | Đánh giá Relevance, Quality, Size, Features; ghi nguồn và quyền sử dụng/tình trạng xác minh |

Thông tin sản phẩm, nhân khẩu học, lịch sử mua, marketing và mùa vụ trong PDF là nhóm dữ liệu cần khảo sát; không giả định dataset có đủ cột hoặc tự tạo số liệu bù phần thiếu.

## 2. Luồng và bàn giao dữ liệu

```text
Collect → Kiểm tra đầu vào → Split cố định
                              ├─ Train → EDA và kết luận
                              │             ↓
                              │       Preprocessing → Features → Baseline → Tuning
                              ├─ Validation → Cùng biến đổi đã fit → Chốt phương án
                              └─ Test → Pipeline đã chốt → Đánh giá cuối

Đầu vào mới → Kiểm tra → Pipeline đã fit → Doanh số dự đoán
```

| Công đoạn | Đầu vào | Đầu ra / điều kiện bàn giao |
| --- | --- | --- |
| Collect | Dataset được phép sử dụng | Nguồn giữ nguyên, nguồn/license và phần chưa xác minh; đơn vị quan sát, target, đơn vị và kỳ dự đoán |
| Kiểm tra đầu vào | Dữ liệu nguồn | Schema, kiểu dữ liệu, thiếu/trùng, target không hợp lệ, báo cáo xử lý và khóa bản ghi |
| Split | Dữ liệu đủ điều kiện | Ba tập cố định, cách chia, số dòng, định danh, phạm vi thời gian/nhóm nếu có |
| EDA | Chủ yếu train | Thống kê target/features, missing/outlier, quan hệ; Relevance/Quality/Size/Features; kết luận hướng xử lý |
| Preprocessing | Tập chia và kết luận EDA | Quy trình dùng chung; imputation/encoding/scaling khi cần; chính sách outlier và ảnh hưởng |
| Features | Train và thông tin hợp lệ lúc predict | Đặc trưng ban đầu/biến thể có lý do, hợp đồng đầu vào dùng chung |
| Phát triển model | Train/validation | Baseline, thử đặc trưng/tuning, metric validation và phương án cuối |
| Test cuối | Pipeline đã chốt và test | MSE/MAE/RMSE, residual, lỗi theo nhóm/thời gian phù hợp, giới hạn |
| Bàn giao | Pipeline đã fit | Artifact tin cậy, kiểm tra lưu/load, predict mới, notebook và hướng dẫn tích hợp |

### Kiểm tra trước split

- Chốt mỗi dòng là giao dịch, sản phẩm, sản phẩm-ngày hay đơn vị khác; xác định target và feature có sẵn lúc predict trước khi xử lý.
- Kiểm tra schema, kiểu dữ liệu, giá trị không hữu hạn, target thiếu/không hợp lệ. Không tự điền target; doanh số âm cần hiểu hoàn trả trước khi coi là lỗi.
- Chỉ bỏ bản sao nhập liệu theo khóa đã xác định; không bỏ giao dịch lặp hợp lệ. Gộp nguồn phải kiểm tra đơn vị và ý nghĩa, không chỉ tên cột.
- Đây là kiểm tra cấu trúc/điều kiện sử dụng, chưa fit imputer, encoder hoặc ngưỡng outlier từ toàn bộ dữ liệu.
- Không ghi đè nguồn; dữ liệu dẫn xuất và thống kê ảnh hưởng lưu riêng khi triển khai.

### Split rồi EDA train

- Dự đoán tương lai: chia liên tiếp theo thời gian, train sớm nhất, validation tiếp theo, test muộn nhất. Giữ cùng kỳ trong một tập; tỷ lệ có thể lệch để giữ ranh giới. Kỳ dự đoán quyết định khoảng cách cần giữ giữa các tập.
- Mốc thiết kế 70/15/15. Chỉ random split khi giả định độc lập phù hợp, seed 42; không stratify target liên tục như nhãn phân loại.
- Nếu mục tiêu là sản phẩm/khách hàng mới, xét group split theo mục tiêu đó. Chưa chốt thuật toán hay cột nhóm khi chưa có dataset.
- Cố định tập chia cho mọi thử nghiệm, ghi số dòng thực tế; không chia lại để lấy điểm tốt hơn.
- EDA chi tiết trên train. Không dùng phân bố target/lỗi test để chọn xử lý. Kết luận phải nêu vấn đề, preprocessing đề xuất, đặc trưng đề xuất, lý do và giới hạn.

### Preprocessing và features

- Chọn cách xử lý thiếu số/phân loại sau EDA; imputation, encoding, scaling và ngưỡng outlier chỉ học train, áp dụng nhất quán cho validation/test và đầu vào mới.
- Mã hóa categorical thành số; ghi chính sách category mới khi triển khai. Scaling chỉ dùng khi mô hình cần.
- Không loại doanh số cao chỉ vì lớn; phân biệt lỗi nhập liệu với khuyến mãi/đợt bán thật. Không học ngưỡng từ validation/test hoặc lọc test để làm đẹp metric.
- Không dùng target cần dự đoán, tổng doanh số tương lai, thông tin sau giao dịch hoặc ID vô nghĩa làm feature; đánh giá ID theo ý nghĩa thực tế.
- Lịch sử mua, popularity/reviews/ratings, giá trị khách hàng và xu hướng mùa vụ chỉ dùng dữ liệu có sẵn lúc predict. Lag/rolling phải loại thông tin kỳ cần dự đoán; không tính tổng hợp toàn bộ dữ liệu rồi chia.
- Không giả định có quảng cáo, ngày lễ, review hay nhân khẩu học; ghi phần thiếu và tác động. Đặc trưng văn bản chỉ xét khi dữ liệu và nhu cầu thực tế hỗ trợ.

## 3. Phát triển mô hình và đánh giá

1. Hoàn thiện Linear Regression baseline trên đặc trưng ban đầu.
2. So sánh Decision Tree, Random Forest, Gradient Boosting bằng cùng split và cách tính metric; cùng cấu hình đặc trưng dùng preprocessing phù hợp.
3. Thử đặc trưng từ EDA, ghi từng thay đổi và metric validation; tránh đổi mọi thứ cùng lúc.
4. Tuning giới hạn trên train/validation. Nếu dùng CV, chia phù hợp thời gian/nhóm và fit toàn bộ preprocessing trong từng fold train.
5. Chọn RMSE validation thấp nhất, báo MAE/MSE; nếu kết quả ngang nhau ưu tiên đơn giản hơn. Không bắt buộc ensemble hoặc mọi thuật toán ngoài PDF.
6. Giữ phương án đã chốt để test cuối; chưa refit train + validation trong thiết kế này. Nếu test đã dùng để điều chỉnh thì không còn là đánh giá cuối độc lập.

MAE/RMSE cùng đơn vị target; MSE có đơn vị bình phương. Báo riêng validation/test với dataset, split, seed nếu có, cấu hình, môi trường và cách chạy lại. Không tự đặt ngưỡng nghiệm thu metric khi chưa có yêu cầu/thực nghiệm.

Phân tích residual và lỗi theo nhóm sản phẩm, mức doanh số hoặc thời gian khi phù hợp. Không suy ra tác động tồn kho/marketing chỉ từ điểm dự đoán; không tự cắt dự đoán âm hoặc đổi thang target sau khi xem test.

## 4. Phân công 7 vai trò và mốc bàn giao

Đây là vai trò dự kiến, chưa gán tên thành viên hoặc deadline.

| Vai trò | Trách nhiệm | Bàn giao |
| --- | --- | --- |
| TV1 | Collect → kiểm tra → split → EDA train | Nguồn, target, tập chia, kết luận; không triển khai preprocessing |
| TV4 | Preprocessing và Feature Engineering | Biến đổi fit train, feature không leakage, thống kê và hợp đồng đầu vào |
| TV2 | Linear Regression | Baseline, thử nghiệm và metric validation |
| TV3 | Decision Tree và Random Forest | So sánh, tuning và metric validation |
| TV5 | Gradient Boosting và tổng hợp chọn model | Thử nghiệm, bảng so sánh và cấu hình chốt bằng validation |
| TV6 | Final Evaluation | Test cuối, MSE/MAE/RMSE, residual và giới hạn |
| TV7 | Tích hợp và bàn giao | Lưu/load, predict mới, notebook, tài liệu và hướng triển khai |

Cả nhóm hỗ trợ collect; mỗi người viết báo cáo phần mình, TV7 tổng hợp. Bàn giao rõ input/output và bằng chứng kiểm tra; hạn chế cùng sửa một phần notebook.

| Mốc | Điều kiện hoàn thành | Phụ thuộc |
| --- | --- | --- |
| M1 — Dữ liệu | Nguồn, quyền sử dụng/tình trạng xác minh, schema, target và kỳ dự đoán | Chọn dataset |
| M2 — Split/EDA | Tập chia cố định, thống kê kiểm tra, kết luận EDA train | M1 |
| M3 — Preprocessing/features | Dùng chung, chỉ học train, feature hợp lệ lúc predict | M2 |
| M4 — Chọn model | Baseline, so sánh/tuning và một phương án chốt bằng validation | M3 |
| M5 — Test cuối | Đủ metric, phân tích lỗi của phương án đã chốt | M4 |
| M6 — Bàn giao | Lưu/load, predict mới, toàn luồng chạy từ kernel sạch | M5 |

Tất cả mốc kỹ thuật chưa thực hiện; chưa có ngày hoàn thành được xác nhận.

## 5. Tổ chức, triển khai và nghiệm thu

- Khung: datasets, docs, notebook, src, tests, reports, agents. Không tạo module giả cho từng bước; notebook chỉ có heading/hướng dẫn, chưa gọi module chưa tồn tại.
- Khi triển khai, module xử lý, notebook gọi và trình bày, Markdown chứa kết luận dài. Không đọc dữ liệu/train khi import.
- Đóng gói preprocessing cần thiết và regressor thành sklearn Pipeline, lưu/load bằng joblib khi dependency được chốt. Features lịch sử phải có nguồn nhất quán lúc train/predict; chỉ load artifact tin cậy.
- Kiểm tra schema, kiểu dữ liệu, missing/category mới theo chính sách đã fit. Predict không fit lại; đầu ra số hữu hạn, đúng số dòng. Demo sản phẩm/marketing mới chỉ dùng feature có sẵn, không khẳng định chất lượng nhóm chưa kiểm chứng.
- Production theo PDF cần chốt môi trường, nguồn đầu vào, tích hợp và giám sát trước khi xây dựng. Lượt này chưa thêm website/API hoặc hạ tầng; chưa tuyên bố deploy.
- Chỉ thêm dependency khi code cần dùng; hiện chưa có requirements.txt hoặc lệnh train/predict.

### Checklist khi triển khai

- [ ] Nguồn không đổi; có nguồn, schema, target/đơn vị/kỳ dự đoán và kiểm tra chất lượng.
- [ ] Split phù hợp, cố định; EDA train có kết luận.
- [ ] Missing/outlier/categorical rõ ràng, chỉ fit train; feature không dùng tương lai.
- [ ] Baseline và so sánh/tuning trên validation; chốt trước test.
- [ ] Test có MSE/MAE/RMSE, phân tích lỗi và giới hạn.
- [ ] Lưu/load và predict nhất quán, kiểm tra đầu vào sai, không fit lại.
- [ ] Notebook chạy từ kernel sạch; một người khác chạy lại theo hướng dẫn trước bàn giao cuối.

### Rủi ro hiện tại

Chưa có dataset nên chưa chốt schema, đơn vị target, kỳ dự đoán, split cụ thể hoặc feature khả thi. Không sao chép dữ liệu, kết quả hay quy tắc dedup văn bản của dự án nguồn. Target không rõ, chia thời gian sai và feature chứa tương lai phải được giải quyết ở M1–M3 trước so sánh mô hình.
