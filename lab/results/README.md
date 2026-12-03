# Bằng chứng chạy bài — Lab 19

[Báo cáo cá nhân](../../report/individual/2A202604020_NguyenDucKhuongLam.md) trình bày cách làm và nhận xét theo mẫu của bài. Thư mục này lưu log chạy thật, run manifest và các lệnh tái lập từ root repo.

## Kết quả M1

| Phạm vi | Bằng chứng | Kết quả |
|---|---|---|
| Phần triển khai | [Code M1](../src/template.py) | Hoàn thiện TODO1 và TODO2, giữ nguyên chữ ký hàm |
| Hai test M1 | [Lượt rà soát](pytest-m1-review.txt) | 2 đạt, 8 test khác không được chọn |
| Quan sát M1 | [Kết quả đọc dữ liệu](m1-proof.txt) | Snapshot 1001 có COD 1.5%, snapshot 1002 có COD 2.0%; snapshot hiện tại vẫn là 1002 |
| Run manifest | [File do M1 tạo](run_manifest.json) | Ghim snapshot 1001 cùng model, dimension, prompt và index |
| File khóa | [FROZEN](frozen-m1.txt) | 17/17 khớp bản phát hành |
| Kiểm tra biên và FROZEN | [Log pytest](pytest-edge.txt) | 20 đạt |
| Nội dung và liên kết tài liệu | [Log pytest](pytest-content.txt) | 5 đạt |

Lượt quan sát mở lại bảng qua catalog và kiểm tra đủ 8 chunk ở mỗi phiên bản. Nội dung được đối chiếu với corpus tương ứng; từng hash được đối chiếu với nội dung chunk. Manifest được sao chép nguyên trạng từ warehouse tạm. Đường dẫn tạm trong log phản ánh lần chạy đó và có thể không còn tồn tại ở máy khác.

Mốc triển khai M1: [f072ef1 — Complete M1 time travel proof and report](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/f072ef1d3ea5345928772aafe4ddfb5334a5d662). Bảng trên dẫn các log và manifest của mốc này.

## Kết quả M2

| Phạm vi | Bằng chứng | Kết quả |
|---|---|---|
| M1–M2 | [Log autograder](pytest-m1-m2.txt) | 3 đạt, 7 test khác không được chọn |
| Quan sát M2 | [Kết quả đọc và ghi](m2-observations.json) | Direct path đọc 8 dòng và chặn ghi; catalog ghi thành 9 dòng, snapshot tiến từ 1001 sang 1002 |
| Tính toàn vẹn và tài liệu | [FROZEN](frozen-m2.txt), [kiểm tra biên và tài liệu](pytest-m2-support.txt) | 17/17 file khóa khớp; 25 test đạt |
| Chạy chương trình | [Smoke](smoke-m2.txt) | Không crash; M1 và M2 có kết quả, các phần còn lại vẫn là placeholder |

Lượt quan sát mở lại bảng sau khi chạy M2, xác nhận 8 dòng gốc được giữ nguyên và chỉ có một chunk bổ sung. Lần ghi bị chặn không thêm dòng X hoặc thay đổi catalog. Reader giữ đường dẫn metadata cũ vẫn đọc 8 dòng sau khi catalog cập nhật. [Audit bổ sung](m2-audit.json) kiểm tra cả thư mục mặc định và bộ dữ liệu ba dòng; [log audit](m2-audit.txt) được giữ riêng.

## Kết quả M3

[Hai test M3 đạt](pytest-m3.txt). [Quan sát ba giai đoạn](m3-observations.json) ghi nhận: sau logical delete, latest có 8 dòng, snapshot trước xóa có 9 dòng và file thu hồi còn; sau expire, snapshot cũ không đọc qua catalog nhưng file còn; sau cleanup, file bị xóa. Kiểm tra thêm xác nhận 8 dòng gốc được giữ nguyên.

## Kết quả M4

[Hai test M4 đạt](pytest-m4.txt). [Quan sát re-embed](m4-observations.json) ghi nhận số lần gọi 8, 2, 8 và tổng 18 dòng vector, gồm 10 dòng 64d và 8 dòng 128d. Hai đoạn đổi nội dung được đối chiếu với corpus. Kiểm tra thêm về chạy lặp, đổi model, nội dung trùng, chiều dài/chuẩn vector và bảo toàn đầu vào đều đạt.

## Kết quả M5

[Test M5 đạt](pytest-m5.txt). [Quan sát pruning](m5-observations.json) xác nhận 4 file theo 4 bưu cục, mỗi file 2 dòng. Lọc HN-CG/HN chỉ đọc 1 file, bỏ qua 3 file và trả đúng hai chunk COD. Kiểm tra các bưu cục khác khớp lọc toàn bộ dữ liệu; không lọc trả 8 dòng và bộ lọc không khớp trả rỗng.

[Lượt kiểm tra chung sau M5](pytest-core-milestones.txt) đạt đủ 8 test core, trước khi triển khai stretch.

Stretch chưa thực hiện. Khi hoàn thiện toàn bài, cần lưu `pytest-core.txt` cho M1–M5, cập nhật `pytest-edge.txt` và thêm `pytest-stretch.txt` nếu làm S1.

## Môi trường và lệnh kiểm tra

Môi trường thực tế được ghi trong [setup-environment.txt](setup-environment.txt). Các lệnh setup:

```bash
uv venv --python /usr/bin/python3 .venv
uv pip install --python .venv/bin/python -r lab/config/requirements.txt
```

Các lệnh dưới kiểm tra phạm vi M1–M2. Chúng dùng tên mới để giữ nguyên bằng chứng đã lưu:

```bash
set -o pipefail
uv run --no-project python lab/tools/check_frozen.py 2>&1 | tee lab/results/frozen-m2-recheck.txt
uv run --no-project python lab/tools/test_lab.py lab/tests/autograder -k 'm1 or m2' -v 2>&1 | tee lab/results/pytest-m1-m2-recheck.txt
uv run --no-project python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py lab/tests/test_content_scope.py -q 2>&1 | tee lab/results/pytest-m2-support-recheck.txt
```

Đọc summary và exit code của từng lệnh. Khi lưu lượt kiểm tra tiếp theo, dùng tên mới để giữ kết quả cũ. Không sửa tay log hoặc JSON, không commit secret hay toàn bộ warehouse tạm.

Có thể tạo lại manifest theo lệnh trong [hướng dẫn M1](../../docs/student_guide.md). Dùng tên bản sao mới khi kiểm tra bổ sung:

```bash
uv run --no-project python -c "import sys,tempfile,shutil; from pathlib import Path; sys.path.insert(0,'lab/src'); import template; result=template.run_time_travel_proof(Path(tempfile.mkdtemp(prefix='lab19_'))); shutil.copyfile(result['manifest_path'],'lab/results/run_manifest-review.json')"
```

## Các lượt chạy ban đầu

| File | Ý nghĩa |
|---|---|
| [baseline-core.txt](baseline-core.txt) | 8 test core thất bại trước khi triển khai TODO |
| [baseline-edge.txt](baseline-edge.txt) | 20 test biên và FROZEN đạt ở trạng thái starter |
| [baseline-smoke.txt](baseline-smoke.txt) | Starter chạy không crash, các giá trị vẫn là placeholder |
| [setup-frozen.txt](setup-frozen.txt) | File khóa nguyên vẹn lúc setup |
| [pytest-m1.txt](pytest-m1.txt) | Hai test M1 đạt sau triển khai lần đầu |

Các log ban đầu giữ nguyên để phân biệt trạng thái trước và sau khi hoàn thiện M1. Smoke không crash chỉ xác nhận chương trình chạy được; việc hoàn thành M1 được đối chiếu bằng test, code và kết quả dữ liệu.
