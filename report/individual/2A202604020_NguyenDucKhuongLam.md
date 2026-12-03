# Báo cáo cá nhân — Lab 19

## 1. Thông tin

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Nguyễn Đức Khương Lam |
| MSSV | 2A202604020 |
| Lớp / khóa | K5 · L3/L4 · Track2 |
| Bài thực hành | Day19 — Lakehouse và quản lý dữ liệu AI có phiên bản |
| Repo bài nộp | [Lakehouse AI Data](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data) |
| Phiên bản bài làm | [Các mốc triển khai và bằng chứng](../../lab/results/README.md) |
| Môi trường | Linux WSL2, Python 3.12.3, NumPy 2.0.2, pytest 8.4.2; quản lý môi trường bằng uv 0.11.33. |

## 2. Tóm tắt cách làm

Bài lab sử dụng dữ liệu chính sách LogiX-VN để thực hành quản lý dữ liệu có phiên bản. Các phần lần lượt kiểm tra time travel bằng run manifest, đọc/ghi qua catalog, xóa dữ liệu qua các bước bảo trì, cập nhật vector theo hash và partition pruning.

Phần stretch quan sát nâng định dạng bảng từ v2 lên v3, xóa một đoạn tài liệu và đọc lại các snapshot trước, sau thay đổi.

Môi trường được tạo bằng uv với đúng các gói của đề. Engine lưu dữ liệu bằng JSON/JSONL để mô phỏng lakehouse; embedder tạo vector bằng hash và không tải model Qwen.

## 3. Kết quả và bằng chứng

Phần triển khai nằm trong [code bài làm](../../lab/src/template.py). Các lệnh chạy lại, mốc thực hiện và kết quả chi tiết được tập hợp trong [danh mục bằng chứng](../../lab/results/README.md).

### M1 — Time Travel và Run Manifest

Bảng được nạp 8 đoạn tài liệu của corpus v1, kèm hash tính từ nội dung mỗi đoạn. Snapshot của bản này được ghi vào run manifest cùng mã lượt chạy, tên bảng và cấu hình model, dimension, prompt, index. Sau đó, bảng được cập nhật bằng corpus v2 theo mã định danh của từng đoạn tài liệu.

Khi bảng đã có chính sách mới, chương trình đọc lại manifest từ đĩa và dùng snapshot đã ghi để truy lại bản cũ. Đoạn chính sách COD được đọc ở cả hai phiên bản cho kết quả:

| Quan sát | Kết quả |
|---|---|
| Đọc snapshot v1 đã ghim | Chính sách COD 1.5% |
| Đọc latest sau cập nhật v2 | Chính sách COD 2.0% |
| Snapshot hiện tại sau time travel | Vẫn là snapshot v2 |
| Dữ liệu lịch sử và latest | Mỗi bản có đủ 8 chunk, nội dung và hash khớp corpus tương ứng |

Kết quả cho thấy có thể truy lại dữ liệu của lượt chạy cũ mà vẫn giữ nguyên bản hiện tại. Time travel chọn phiên bản để đọc, còn rollback làm thay đổi phiên bản mà bảng đang sử dụng.

Hai test M1 đều đạt. Kiểm tra bổ sung mở lại bảng qua catalog và đối chiếu nội dung, hash với dữ liệu nguồn.

### M2 — Direct Path và Catalog

Bảng được nạp 8 đoạn tài liệu của corpus v1. Reader mở trực tiếp đường dẫn metadata đọc được toàn bộ dữ liệu, nhưng lần thử ghi bị từ chối bằng lỗi `PermissionError`. Tiếp đó, bảng được mở lại qua catalog và bổ sung một đoạn tài liệu mới.

| Quan sát | Kết quả |
|---|---|
| Đọc trực tiếp theo đường dẫn | 8 dòng |
| Thử ghi trực tiếp | Bị chặn |
| Đọc qua catalog sau khi bổ sung dữ liệu | 9 dòng |
| Snapshot sau khi ghi qua catalog | Tiến sang snapshot mới |

Kết quả cho thấy trong engine của lab, đường dẫn metadata cho phép đọc một phiên bản đã xác định, còn thao tác ghi được thực hiện qua catalog để cập nhật thông tin bảng. Reader giữ đường dẫn metadata cũ tiếp tục đọc phiên bản trước sau khi catalog tiến lên. Test M2 đạt; kiểm tra bổ sung xác nhận các dòng gốc vẫn giữ nguyên và dòng ghi thử bị chặn không xuất hiện.

### M3 — Delete-But-Still-There

Đoạn tài liệu thu hồi được ghi ở một file riêng sau khi nạp corpus v1. Chương trình thực hiện lần lượt xóa logic, expire các snapshot cũ và dọn file không còn được tham chiếu, đồng thời ghi nhận trạng thái ngay sau từng bước.

| Giai đoạn | Đọc qua bảng hiện tại | Đọc snapshot trước xóa qua catalog | File thu hồi |
|---|---|---|---|
| Sau xóa logic | Không còn đoạn thu hồi | Vẫn đọc được | Còn trên đĩa |
| Sau expire | Không còn đoạn thu hồi | Không đọc được | Vẫn còn trên đĩa |
| Sau cleanup | Không còn đoạn thu hồi | Không đọc được | Đã bị xóa |

Kết quả cho thấy xóa logic làm thay đổi dữ liệu nhìn thấy, expire loại snapshot khỏi metadata hiện hành, còn cleanup mới xóa file vật lý. Hai test M3 đạt. Kiểm tra bổ sung xác nhận chỉ file thu hồi bị dọn và 8 đoạn tài liệu gốc vẫn giữ nguyên.

### M4 — Hash-Keyed Incremental Re-Embed

Mỗi vector được nhận diện bằng bộ ba gồm hash nội dung, model và số chiều. Các dòng vector cũ được giữ lại; chương trình chỉ gọi embedder khi chưa có khóa tương ứng, đồng thời ghi nhận khóa mới ngay để tránh nhúng trùng trong cùng lượt.

| Lượt xử lý | Số lần gọi embedder | Tổng dòng vector sau lượt |
|---|---:|---:|
| Corpus v1 ở 64 chiều | 8 | 8 |
| Corpus v2 ở 64 chiều | 2 | 10 |
| Corpus v2 ở 128 chiều | 8 | 18 |

Hai lần gọi ở lượt cập nhật tương ứng đúng hai đoạn COD thay đổi. Sau chuyển chiều, vector 64 và 128 chiều cùng tồn tại. Hai test M4 đạt; kiểm tra bổ sung xác nhận chạy lại cùng cấu hình không gọi embedder, đổi model tạo vector mới và nội dung trùng trong một lượt chỉ được nhúng một lần. Vector có đúng số chiều, còn dữ liệu đầu vào và vector cũ được giữ nguyên.

### M5 — Partition Pruning

Dữ liệu được nhóm thành 4 file theo bưu cục, mỗi file có 2 đoạn tài liệu. Bảng dùng phân vùng bucket cho bưu cục và lấy tiền tố 2 ký tự của vùng. Khi lọc bưu cục HN-CG và vùng HN, plan cho kết quả:

| Tổng file | File được đọc | File được bỏ qua |
|---:|---:|---:|
| 4 | 1 | 3 |

Truy vấn trả đúng hai đoạn chính sách COD: CHUNK-COD-01A và CHUNK-COD-01B. Test M5 đạt; kiểm tra bổ sung cho các bưu cục khác đều khớp với lọc toàn bộ corpus. Khi không lọc, hệ thống đọc đủ 8 dòng; bộ lọc không có dữ liệu trả về rỗng.

### Stretch S1: v2→v3 (tùy chọn, +5)

Bảng định dạng v2 được nạp corpus v1, sau đó nâng metadata lên v3 và xóa CHUNK-SLA-04B. Snapshot trước thay đổi vẫn đọc được 8 dòng; snapshot sau xóa còn 7 dòng, có row ID và giữ nguyên nội dung của các dòng còn lại.

Hai test stretch đạt. Kiểm tra bổ sung xác nhận đúng một chunk bị xóa, row ID của các dòng còn lại không đổi và sidecar trỏ đúng row ID bị xóa. File này là JSON mô phỏng deletion vector, chưa phải Puffin binary chuẩn. Phần SQL DuckDB được đọc để đối chiếu cách dùng time travel và pruning, chưa chạy trên một môi trường Iceberg thực tế.

### Bằng chứng

| Phần | Bằng chứng |
|---|---|
| M1 | [Hai test đạt](../../lab/results/pytest-m1-review.txt), [kết quả quan sát](../../lab/results/m1-proof.txt), [run manifest](../../lab/results/run_manifest.json) |
| M2 | [Ba test M1–M2 đạt](../../lab/results/pytest-m1-m2.txt), [kết quả đọc và ghi](../../lab/results/m2-observations.json) |
| M3 | [Hai test đạt](../../lab/results/pytest-m3.txt), [ba giai đoạn xóa](../../lab/results/m3-observations.json) |
| M4 | [Hai test đạt](../../lab/results/pytest-m4.txt), [các lượt nhúng và kiểm tra bổ sung](../../lab/results/m4-observations.json) |
| M5 | [Test đạt](../../lab/results/pytest-m5.txt), [plan và đối chiếu với lọc toàn bộ dữ liệu](../../lab/results/m5-observations.json) |
| S1 | [Hai test đạt](../../lab/results/pytest-stretch.txt), [snapshot, row ID và sidecar](../../lab/results/s1-observations.json) |

Các lượt tổng kiểm và mốc triển khai được tập hợp trong [danh mục bằng chứng](../../lab/results/README.md).

## 4. Quyết định kỹ thuật

Đoạn thu hồi ở M3 được ghi riêng để có thể theo dõi và xóa file đó mà vẫn giữ file chứa dữ liệu còn sử dụng. Các trạng thái được ghi nhận trước khi chạy bước bảo trì tiếp theo để phân biệt tác dụng của từng thao tác.

Khóa vector có cả model và số chiều để tránh dùng lại vector của cấu hình khác. Việc giữ dòng cũ giúp chuyển cấu hình mà vẫn còn dữ liệu của phiên bản trước, đổi lại cần lưu nhiều dòng hơn. Các quyết định này được kiểm chứng trong engine mô phỏng; chưa đánh giá một hệ thống Iceberg phân tán hoặc chất lượng tìm kiếm ngữ nghĩa.

## 5. Khó khăn và cách xử lý

Điểm cần chú ý là snapshot ID dùng để xác định phiên bản dữ liệu cần đọc. Bài làm lấy ID do engine trả về, lưu vào manifest rồi dùng ID đọc từ file để truy vấn. Sau khi đọc lịch sử, snapshot hiện tại được đối chiếu với snapshot v2 để kiểm tra bảng vẫn giữ phiên bản mới.

Kiểm tra tài liệu từng phát hiện liên kết tới file audit chưa được tạo. Sau khi sinh file từ lượt chạy kiểm chứng, các liên kết được kiểm tra lại và đạt. Log trước và sau khi xử lý được giữ riêng trong danh mục bằng chứng.

## 6. Tự đánh giá và sử dụng AI

Cả năm milestone core đạt [8/8 test](../../lab/results/pytest-core.txt); stretch đạt [2/2 test riêng](../../lab/results/pytest-stretch.txt). Các điều kiện trọng tâm của M1, M3 và M4 đã được đối chiếu qua dữ liệu lịch sử, ba giai đoạn xóa và số lần gọi embedder. Phần stretch được ghi riêng ngoài 100 điểm core theo rubric.

Kiểm tra biên và FROZEN đạt [20 test](../../lab/results/pytest-edge.txt); [17/17 file khóa](../../lab/results/frozen-final.txt) khớp bản phát hành. Phần kiểm tra nội dung tài liệu đạt [5 test](../../lab/results/pytest-content.txt). Các kết quả này thuộc phạm vi engine mô phỏng của đề.

Tôi sử dụng Codex (OpenAI) hỗ trợ tìm hiểu các khái niệm lakehouse; trao đổi cách triển khai, hoàn thiện bài làm và rà soát code. Nội dung trao đổi tập trung vào cách ghim snapshot, phân biệt các giai đoạn xóa, chọn khóa vector và giải thích kết quả pruning, nâng định dạng bảng. Công cụ cũng hỗ trợ phân tích kết quả kiểm tra và góp ý cách trình bày báo cáo.

Việc kiểm chứng gồm chạy chương trình và autograder, mở lại bảng qua catalog, đối chiếu dữ liệu nguồn và kiểm tra trạng thái file theo từng bước. Các kiểm tra bổ sung đối chiếu vector, kết quả lọc toàn bộ dữ liệu, row ID và sidecar xóa. Log và manifest được giữ nguyên từ kết quả chạy thực tế.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành](../../docs/student_guide.md) và [bài tập](../../docs/exercises.md): trình tự thực hiện và hợp đồng đầu ra.
- [Checkpoint](../../docs/CHECKPOINTS.md), [rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md) và [cách nộp](../../docs/SUBMISSION.md): tiêu chí hoàn thành và bằng chứng.
- [Phạm vi mô phỏng](../../docs/references/README.md), [engine được cấp](../../lab/src/lakehouse_engine.py) và [code bài làm](../../lab/src/template.py): cơ sở giải thích hành vi đọc snapshot.
- [SQL tham khảo của đề](../../docs/references/duckdb/iceberg_duckdb_reference.sql): đối chiếu cách biểu diễn thao tác trên môi trường Iceberg thực tế.
