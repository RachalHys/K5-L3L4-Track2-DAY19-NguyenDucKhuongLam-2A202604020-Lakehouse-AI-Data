# Báo cáo cá nhân — Lab 19

## 1. Thông tin

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Nguyễn Đức Khương Lam |
| MSSV | 2A202604020 |
| Khóa / bài lab | K5 · L3/L4 · Track2 · Day19 |
| Repo bài nộp | [Lakehouse AI Data](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data) |
| Môi trường | Linux WSL2, Python 3.12.3, NumPy 2.0.2, pytest 8.4.2; quản lý môi trường bằng uv 0.11.33. |

## 2. Tóm tắt cách làm

Bài lab sử dụng dữ liệu chính sách LogiX-VN để tìm hiểu cách quản lý và truy lại dữ liệu đã dùng cho một lượt chạy AI. Ở M1, chính sách COD được cập nhật từ v1 sang v2, sau đó đọc lại bản cũ dựa trên run manifest. Các phần còn lại sẽ được thực hiện ở những milestone tiếp theo.

Môi trường Python được tách riêng bằng uv và cài đúng các gói của đề. Bài thực hành chạy cục bộ trên engine JSON/JSONL mô phỏng lakehouse. M1 ghi nhận cấu hình của lượt chạy và kiểm tra phiên bản dữ liệu, chưa tạo embedding hay chạy trợ lý AI thật.

## 3. Kết quả và bằng chứng

Phần triển khai nằm trong [code bài làm](../../lab/src/template.py). Các lệnh chạy lại, mốc thực hiện và kết quả chi tiết được tập hợp trong [danh mục bằng chứng](../../lab/results/README.md).

### M1 — Time Travel và Run Manifest

Đầu tiên, 8 đoạn tài liệu của corpus v1 được nạp vào bảng, kèm hash tính từ nội dung mỗi đoạn. Snapshot của bản này được ghi vào run manifest cùng mã lượt chạy, tên bảng và cấu hình model, dimension, prompt, index. Sau đó, bảng được cập nhật bằng corpus v2 theo mã định danh của từng đoạn tài liệu.

Khi bảng đã có chính sách mới, chương trình đọc lại manifest từ đĩa và dùng snapshot đã ghi để truy lại bản cũ. Đoạn chính sách COD được đọc ở cả hai phiên bản cho kết quả:

| Quan sát | Kết quả |
|---|---|
| Đọc snapshot v1 đã ghim | Chính sách COD 1.5% |
| Đọc latest sau cập nhật v2 | Chính sách COD 2.0% |
| Snapshot hiện tại sau time travel | Vẫn là snapshot v2 |
| Dữ liệu lịch sử và latest | Mỗi bản có đủ 8 chunk, nội dung và hash khớp corpus tương ứng |

Kết quả cho thấy có thể truy lại chính sách 1.5% của lượt chạy cũ trong khi bản hiện tại vẫn giữ chính sách 2.0%. Time travel chỉ chọn phiên bản cần đọc, còn rollback sẽ thay đổi phiên bản mà bảng đang sử dụng. Manifest giúp xác định lượt chạy đã dùng dữ liệu và cấu hình nào; snapshot cũ cần được giữ trong kho để có thể đọc lại.

Hai test M1 đều đạt. Kiểm tra bổ sung mở lại bảng qua catalog, đối chiếu đủ 8 đoạn tài liệu và hash của từng bản với dữ liệu nguồn.

### M2 — Direct Path và Catalog

Chưa thực hiện.

### M3 — Delete-But-Still-There

Chưa thực hiện.

### M4 — Hash-Keyed Incremental Re-Embed

Chưa thực hiện.

### M5 — Partition Pruning

Chưa thực hiện.

### Stretch S1: v2→v3 (tùy chọn, +5)

Chưa thực hiện.

### Bằng chứng

| Phần | Bằng chứng |
|---|---|
| M1 | [Hai test đạt](../../lab/results/pytest-m1-review.txt), [kết quả quan sát](../../lab/results/m1-proof.txt), [run manifest](../../lab/results/run_manifest.json) |
| Tính toàn vẹn | [Kiểm tra FROZEN](../../lab/results/frozen-m1.txt), [kiểm tra biên và FROZEN](../../lab/results/pytest-edge.txt) |
| Tài liệu | [Kiểm tra nội dung](../../lab/results/pytest-content.txt) và [lệnh tái lập, các lượt chạy ban đầu](../../lab/results/README.md) |

## 4. Quyết định kỹ thuật

Run manifest được lưu trước khi cập nhật bảng và được đọc lại từ đĩa khi truy vấn lịch sử. Nhờ vậy, phiên bản cần đọc được lấy từ thông tin đã lưu của lượt chạy. Sau khi đọc bản cũ, snapshot hiện tại được đối chiếu với snapshot v2 để xác nhận bảng vẫn giữ phiên bản mới.

Engine JSON/JSONL cho phép quan sát hành vi ngay trên máy. Kết quả này thuộc phạm vi mô phỏng của đề, chưa kiểm chứng một hệ thống Iceberg hoặc catalog phân tán thực tế.

## 5. Khó khăn và cách xử lý

Ở bản khung ban đầu, chương trình chạy được nhưng các test chức năng chưa đạt vì những bước xử lý còn để trống. Sau khi bổ sung phần tạo manifest và đọc lại dữ liệu lịch sử, cả hai test M1 đều đạt. Kết quả trước và sau khi triển khai được lưu riêng để đối chiếu.

Phần cần chú ý là phân biệt mã snapshot với dữ liệu mà snapshot tham chiếu, đồng thời theo dõi xem việc đọc bản cũ có làm thay đổi bản hiện tại hay không. Bài làm sử dụng mã snapshot do engine trả về và kiểm tra trạng thái bảng sau khi đọc.

## 6. Tự đánh giá và sử dụng AI

M1 đã hoàn thành hai TODO và đạt hai test tương ứng. Kết quả đáp ứng các điều kiện M1 trong rubric: chính sách cũ là 1.5%, latest là 2.0% và snapshot hiện tại vẫn là v2 sau time travel. Nội dung, hash và tính toàn vẹn của file khóa cũng đã được kiểm tra.

M2–M5 và stretch chưa thực hiện; kết quả hiện tại mới phản ánh phạm vi M1. Việc đánh giá điểm còn căn cứ code, bằng chứng và giải thích theo rubric.

Tôi sử dụng Codex (OpenAI) hỗ trợ xây dựng và rà soát bài làm, giải thích khái niệm, phân tích kết quả và biên tập báo cáo. Việc kiểm chứng dựa trên chạy chương trình, autograder và đối chiếu dữ liệu nguồn; log được giữ nguyên từ các lượt chạy.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành](../../docs/student_guide.md) và [bài tập](../../docs/exercises.md): luồng M1 và hợp đồng đầu ra.
- [Checkpoint](../../docs/CHECKPOINTS.md), [rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md) và [cách nộp](../../docs/SUBMISSION.md): tiêu chí hoàn thành và bằng chứng.
- [Phạm vi mô phỏng](../../docs/references/README.md), [engine được cấp](../../lab/src/lakehouse_engine.py) và [code bài làm](../../lab/src/template.py): cơ sở giải thích hành vi đọc snapshot.
