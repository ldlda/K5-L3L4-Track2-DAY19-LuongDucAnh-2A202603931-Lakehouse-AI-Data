# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Lương Đức Anh
- **MSSV:** 2A202603931
- **Lớp:** K5 · L3/L4 · Track2 *(cập nhật mã lớp cụ thể nếu có)*
- **Repo bài nộp:** https://github.com/ldlda/K5-L3L4-Track2-DAY19-LuongDucAnh-2A202603931-Lakehouse-AI-Data
- **Commit được nộp:** *(cập nhật hash commit sau khi commit & push)*
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - OS: `Linux 6.12.0-208.112.5.3.el9uek.aarch64` (`aarch64`)
  - Python: `Python 3.9.25`
  - Dependencies: `numpy==1.23.5`, `pytest==8.4.2`

## 2. Tóm tắt cách làm

*(Xem lại và chỉnh theo văn phong của bạn trước khi nộp)*

Hoàn thiện 7 hàm TODO trong [`../../lab/src/template.py`](../../lab/src/template.py) bao gồm toàn bộ 5 milestone core (CP1–CP5) và phần mở rộng Stretch S1:
- **Ghim run manifest & Time Travel (M1):** Tạo `run_manifest.json` lưu `run_id`, `table_name`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`; sau khi cập nhật corpus lên v2, nạp lại manifest từ đĩa để đọc snapshot cũ mà không đổi con trỏ `current_snapshot_id`.
- **Direct Path vs. Catalog (M2):** Đối chiếu đọc trực tiếp file metadata (`DirectPathTableReader` chỉ đọc, chặn ghi bằng `PermissionError`) với ghi atomic qua `LocalIcebergCatalog`.
- **Xóa logic và xóa vật lý (M3):** Tách chunk thu hồi ra file riêng để quan sát 3 giai đoạn: `logical_delete` → `expire_snapshots(keep_last=1)` → `remove_orphan_files()`.
- **Cập nhật vector tăng dần theo content hash (M4):** Dùng khóa tổ hợp `(chunk_hash, model_id, dimension)` để chỉ gọi embedder cho nội dung hoặc cấu hình mới, giữ nguyên các dòng vector cũ để song song tồn tại `64d` và `128d`.
- **Partition Pruning (M5):** Phân vùng theo `bucket(4, depot_id)` và `truncate(2, region)` trên 4 file bưu cục để bỏ qua file không khớp ở tầng manifest.
- **Stretch S1 (v2 → v3):** Nâng `format-version` từ 2 lên 3, xóa logic tạo sidecar JSON mô phỏng deletion vector và kiểm chứng Time Travel giữa snapshot v2 (8 dòng) và v3 (7 dòng).

**Giới hạn mô phỏng:**
- `lakehouse_engine.py` sử dụng các file JSON/JSONL cục bộ để mô phỏng khái niệm Iceberg v2/v3 (không tạo file Parquet/Avro/Puffin nhị phân chuẩn để mở trực tiếp bằng DuckDB/Spark).
- `DeterministicMrlEmbedder` là test double sinh vector xác định từ SHA-256 của token (không tải model Qwen và không mang ngữ nghĩa thật).
- `bucket_transform` dùng MD5 và `os.replace` + file lock cục bộ thay cho REST Catalog phân tán thực tế.

## 3. Kết quả và bằng chứng

- Code bài làm: [`../../lab/src/template.py`](../../lab/src/template.py)
- Kiểm tra file khóa: `python3 lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`
- Log tự kiểm core (M1–M5): [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected`)
- Log kiểm tra biên & FROZEN: [`../../lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed`)
- Log Stretch S1: [`../../lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected`)
- Run manifest sinh bởi M1: [`../../lab/results/run_manifest.json`](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -k m1 -q`
- **Bằng chứng:** [`../../lab/results/run_manifest.json`](../../lab/results/run_manifest.json), [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Kết quả quan sát được:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - Đọc Time Travel từ `snapshot_id=1001` (nạp từ `run_manifest.json`) trả về 8 `chunk_hash` và nội dung `CHUNK-COD-01A` chứa `1.5%`.
  - Đọc latest (`snap_v2 = 1002`) trả về nội dung `CHUNK-COD-01A` chứa `2.0%`.
  - Thao tác đọc Time Travel chỉ đọc metadata/manifest của snapshot cũ nên không làm rollback con trỏ snapshot hiện tại.

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -k m2 -q`
- **Bằng chứng:** [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Kết quả quan sát được:**
  - `direct_read_count = 8`, `direct_write_blocked = True` (`DirectPathTableReader.write_rows` ném `PermissionError`).
  - Ghi thêm 1 chunk qua `LocalIcebergCatalog` thành công: `catalog_count_after_write = 9`, `catalog_snapshot_advanced = True`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -k m3 -q`
- **Bằng chứng:** [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Kết quả quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, nhưng `present_in_prior_snapshot = True` và `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: đọc snapshot cũ ném `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng file dữ liệu vật lý vẫn còn (`physical_file_exists_after_expire_before_orphan = True`).
  - Sau `remove_orphan_files()`: file mồ côi bị xóa vật lý (`physical_file_exists_after_orphan_cleanup = False`, `removed_orphan_files` chứa 1 file `data/part-*.jsonl`).

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -k m4 -q`
- **Bằng chứng:** [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Kết quả quan sát được:**
  - Lần 1 (v1, 64d): `initial_embed_calls = 8`.
  - Lần 2 (v2, 64d): `incremental_embed_calls = 2` (chỉ tính lại 2 chunk đổi nội dung là `CHUNK-COD-01A` và `CHUNK-COD-01B`, bỏ qua 6 chunk giữ nguyên `chunk_hash`).
  - Lần 3 (v2, 128d): `cutover_dim128_calls = 8`.
  - Tổng cộng `total_embedding_rows = 18` (8 + 2 ở `64d` và 8 ở `128d`), `has_both_dim64_and_dim128 = True`.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -k m5 -q`
- **Bằng chứng:** [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Kết quả quan sát được:**
  - Chia dữ liệu theo 4 bưu cục (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) thành `total_files = 4`.
  - Khi lọc `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_pruned = 3`, `files_scanned = 1`, trả đúng `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -m stretch -q`
- **Bằng chứng:** [`../../lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)
- **Kết quả quan sát được:**
  - Đã hoàn thành Stretch S1 (+5 điểm ngoài 100 điểm core).
  - `format_version_after_upgrade = 3`, `v2_snapshot_count = 8`, `v3_snapshot_count = 7` (chênh lệch đúng 1 chunk đã xóa là `CHUNK-COD-01A`).
  - `puffin_dv_created = True` (tạo sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector), `row_ids_present = True` (các dòng đều có `_row_id`).

## 4. Quyết định kỹ thuật

*(Tự bổ sung/chỉnh sửa góc nhìn kỹ thuật của bạn)*

- **Tách dữ liệu theo `depot_id` ở M5 và dùng khóa `(chunk_hash, model_id, dimension)` ở M4:**
  - Ở M4, việc giữ lại toàn bộ các dòng vector cũ thay vì ghi đè tại chỗ đánh đổi dung lượng lưu trữ lấy khả năng cutover an toàn giữa `64d` và `128d` (và tránh tính lại vector cho các chunk không đổi nội dung).
  - Trong production thực tế, bảng Iceberg lưu dữ liệu dạng Parquet/Avro với metadata nhị phân, REST Catalog hỗ trợ CAS phân tán trên object storage (S3/GCS), và Iceberg v3 dùng file Puffin nhị phân chứa Roaring Bitmap deletion vectors thay cho file JSON sidecar như engine mô phỏng của bài.

## 5. Khó khăn và cách xử lý

*(Ghi lại lỗi hoặc điểm bạn gặp phải khi chạy và kiểm chứng thực tế)*

- Lưu ý giữ nguyên các file trong danh sách `FROZEN.sha256` và chỉ chỉnh sửa `lab/src/template.py`, đồng thời kiểm tra lại bằng `python3 lab/tools/check_frozen.py` trước khi lưu log.
- Đảm bảo `run_time_travel_proof` tạo thư mục `warehouse_dir` kể cả khi truyền `None` hoặc đường dẫn chưa tồn tại để `run_manifest.json` luôn ghi và đọc lại ổn định.

## 6. Tự đánh giá và sử dụng AI

- **Tự đánh giá theo `docs/RUBRIC.md`:**
  - CP0 (Môi trường & FROZEN): Đạt (`FROZEN OK: 17/17`).
  - CP1 (M1 Time Travel & Run Manifest): Đạt (2/2 test M1 pass, có `run_manifest.json`).
  - CP2 (M2 Direct Path vs Catalog): Đạt (1/1 test M2 pass).
  - CP3 (M3 Delete-But-Still-There): Đạt (2/2 test M3 pass).
  - CP4 (M4 Hash-Keyed Re-Embed): Đạt (2/2 test M4 pass).
  - CP5 (M5 Partition Pruning): Đạt (1/1 test M5 pass).
  - S1 (Stretch v2→v3): Đạt (2/2 test stretch pass).
- **Sử dụng AI:**
  - Công cụ: Antigravity (trợ lý AI trong terminal).
  - Mục đích: Đọc cấu trúc repo, giải thích yêu cầu từng milestone, hỗ trợ viết code triển khai các TODO trong `lab/src/template.py` và dựng khung báo cáo với thông tin/log thực tế.
  - Cách tự kiểm chứng: Chạy trực tiếp `python3 lab/tools/check_frozen.py`, `python3 lab/src/template.py`, toàn bộ bộ test autograder (`pytest-core.txt`, `pytest-stretch.txt`) và `test_edge_cases.py` + `test_frozen.py` (`pytest-edge.txt`); tự đọc lại code và báo cáo để giải thích khi vấn đáp.

## 7. Tài liệu tham khảo

- Tài liệu đề bài trong repo: `README.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/RULES.md`, `docs/SUBMISSION.md`.
- Không sử dụng nguồn code bên ngoài.
