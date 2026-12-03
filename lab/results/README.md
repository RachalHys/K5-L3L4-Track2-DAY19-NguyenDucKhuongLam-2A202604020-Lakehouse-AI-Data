# Bằng chứng chạy bài — Lab 19

[Báo cáo cá nhân](../../report/individual/2A202604020_NguyenDucKhuongLam.md) trình bày cách làm, kết quả và nhận xét theo mẫu Day19. Thư mục này lưu output chạy thật và các lệnh tái lập từ root repo.

## Kết quả tổng kiểm

| Phạm vi | Log | Kết quả |
|---|---|---|
| Core M1–M5 | [pytest-core.txt](pytest-core.txt) | 8 đạt, 2 test stretch không được chọn |
| Kiểm tra biên và FROZEN | [pytest-edge.txt](pytest-edge.txt) | 20 đạt |
| Stretch S1 | [pytest-stretch.txt](pytest-stretch.txt) | 2 đạt, 8 test core không được chọn |
| Nội dung tài liệu | [pytest-content.txt](pytest-content.txt) | 5 đạt |
| File khóa | [frozen-final.txt](frozen-final.txt) | 17/17 khớp bản phát hành |
| Chạy chương trình | [smoke-final.txt](smoke-final.txt) | Cả năm phần core và S1 chạy không crash |

[Audit theo rubric](ta-review.json) đối chiếu lại dữ liệu, cấu trúc vector, snapshot, sidecar xóa, chữ ký hàm và liên kết báo cáo. [Log audit](ta-review.txt) giữ kết quả các kiểm tra. Audit ghi phạm vi tiêu chí được kiểm chứng; điểm chính thức do TA đánh giá theo rubric.

## Bằng chứng theo milestone

| Phần | Kiểm tra | Quan sát |
|---|---|---|
| M1 | [Hai test](pytest-m1-review.txt) | [Time travel](m1-proof.txt), [run manifest](run_manifest.json) |
| M2 | [Ba test M1–M2](pytest-m1-m2-audit.txt) | [Đọc và ghi](m2-observations.json), [audit bổ sung](m2-audit.json) |
| M3 | [Hai test](pytest-m3.txt) | [Ba giai đoạn xóa](m3-observations.json) |
| M4 | [Hai test](pytest-m4.txt) | [Các lượt nhúng và kiểm tra bổ sung](m4-observations.json) |
| M5 | [Một test](pytest-m5.txt) | [Pruning và đối chiếu với lọc toàn bộ dữ liệu](m5-observations.json) |
| S1 | [Hai test theo milestone](pytest-s1.txt) | [Snapshot, row ID và sidecar](s1-observations.json) |

M3 ghi nhận trạng thái ngay sau logical delete, expire và cleanup; chỉ file thu hồi bị dọn, các dòng gốc được giữ nguyên. M4 kiểm tra đúng hai đoạn đổi nội dung, chạy lặp không nhúng thêm, đổi model tạo vector mới và nội dung trùng chỉ được nhúng một lần. M5 đối chiếu bộ lọc của cả bốn bưu cục với corpus. S1 đối chiếu chunk bị xóa và row ID với nội dung sidecar.

Các warehouse tạm có thể tạo lại, không được commit. Đường dẫn tạm trong log phản ánh máy và lần chạy đó. Sidecar của bài là JSON mô phỏng Puffin; SQL DuckDB chỉ được đọc tham khảo, chưa thực nghiệm trên hệ thống Iceberg thật.

## Mốc triển khai

| Phần | Commit |
|---|---|
| M1 | [f072ef1](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/f072ef1d3ea5345928772aafe4ddfb5334a5d662) |
| M2 | [24140fe](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/24140fe) |
| M3 | [ffa0bbc](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/ffa0bbc) |
| M4 | [c5f3b2f](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/c5f3b2f) |
| M5 | [841151e](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commit/841151e) |

Mốc hoàn thiện S1 và tổng kiểm là commit chứa báo cáo, các log cuối và ta-review.json trong [lịch sử Git](https://github.com/RachalHys/K5-L3L4-Track2-DAY19-NguyenDucKhuongLam-2A202604020-Lakehouse-AI-Data/commits/main). Các bản code giữa milestone có thể khác hash toàn file; audit cuối ghi SHA-256 của bản hoàn thiện.

## Môi trường và tái lập

Thông tin phiên bản thực tế nằm trong [setup-environment.txt](setup-environment.txt). Lệnh tạo môi trường ban đầu:

```bash
uv venv --python /usr/bin/python3 .venv
uv pip install --python .venv/bin/python -r lab/config/requirements.txt
```

Các lệnh tự kiểm trên bản hoàn thiện:

```bash
uv run --no-project python lab/tools/check_frozen.py
uv run --no-project python lab/tools/test_lab.py lab/tests/autograder -q -m 'not stretch'
uv run --no-project python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
uv run --no-project python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
uv run --no-project python lab/tools/test_lab.py lab/tests/test_content_scope.py -q
uv run --no-project python lab/src/template.py
```

Để lưu lượt mới, dùng tên khác và giữ exit code của pipeline, ví dụ:

```bash
set -o pipefail
uv run --no-project python lab/tools/test_lab.py lab/tests/autograder -q -m 'not stretch' 2>&1 | tee lab/results/pytest-core-recheck.txt
```

Manifest được giữ nguyên từ kết quả M1. Có thể tạo lại bản sao bằng lệnh trong [hướng dẫn](../../docs/student_guide.md); không chỉnh tay snapshot hoặc các trường cấu hình.

## Các lượt trước khi hoàn thiện

<details>
<summary>Log ban đầu và kiểm tra theo tiến độ</summary>

- [Core starter](baseline-core.txt), [edge starter](baseline-edge.txt) và [smoke starter](baseline-smoke.txt): trạng thái trước khi làm TODO.
- [Môi trường lúc setup](setup-environment.txt), [FROZEN lúc setup](setup-frozen.txt).
- [Test M1 lần đầu](pytest-m1.txt), [edge tại M1](pytest-edge-m1.txt), [nội dung tại M1](pytest-content-m1.txt), [FROZEN M1](frozen-m1.txt).
- [M1–M2 trước audit](pytest-m1-m2.txt), [kiểm tra hỗ trợ M2](pytest-m2-support.txt), [smoke M2](smoke-m2.txt), [FROZEN M2](frozen-m2.txt).
- [Kiểm tra hỗ trợ ở lượt audit M2](pytest-m2-support-audit.txt), [log audit riêng](m2-audit.txt), [FROZEN ở lượt audit](frozen-m2-audit.txt).
- [Core sau M5](pytest-core-milestones.txt): đủ 8 test trước khi triển khai S1.
- [Kiểm tra liên kết trước khi tạo file audit](pytest-content-before-audit.txt): một liên kết chưa có file đích; sau khi audit tạo bằng chứng, lượt tổng kiểm nội dung đạt đủ 5 test.

Các log giữ nguyên output từng lượt. Bản edge và nội dung cũ đã được lưu riêng trước khi tạo log tổng kiểm mới.

</details>
