# Bài nộp Day 21 · DMS — Nhóm 53 (`day21-g01`)

## Phiên bản công cụ & quy chuẩn

* **CVAT:** `2.81.0` (đọc trực tiếp từ server qua `python -m dms_lab preflight`)
* **Toolkit:** `dms_lab 1.1.0`
* **Guideline:** `dms-lab-v1.1`
* **Gói dữ liệu:** `day21-g01` (`manifest_version`: `68483fe04394`)

## Lệnh chạy lại (Reproducibility)

Chạy từ thư mục gốc của repo sau khi đã giải nén gói nhóm `day21-g01-package.zip` vào `data/` và kích hoạt môi trường Python:

```bash
# 1. Kiểm tra môi trường, schema, manifest (offline)
python -m dms_lab preflight --cvat off

# 2. Chuẩn hóa và kiểm tra lượt before (từ 6 ZIP đã làm sạch trong submission/exports/before)
python -m dms_lab normalize --input submission/exports/before --out work/before --manifest submission/manifest
python -m dms_lab check --input work/before --out reports/before

# 3. Chuẩn hóa và kiểm tra lượt after (từ 6 ZIP đã làm sạch trong submission/exports/after)
python -m dms_lab normalize --input submission/exports/after --out work/after --manifest submission/manifest
python -m dms_lab check --input work/after --out reports/after

# 4. Chuẩn hóa bản overlap (-r2) và đo đồng thuận trên phần giao
python -m dms_lab normalize --input submission/exports/overlap --out work/overlap --manifest submission/manifest
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Ra quyết định QC trước/sau theo từng tầng và sinh mẫu phiếu QC
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv --manifest submission/manifest
```

## Bảng đóng góp thành viên

| Thành viên | Mã học viên | Vai trò | Đóng góp |
|---|---|---|---|
| Phan Thanh Hào (A) | `2A202603165` | Annotator c1 | Tạo task và gán nhãn state + landmark (kể cả ảnh thật LaPa `g01-c1r`) cho clip `g01-c1`, xuất và làm sạch ZIP. |
| Nguyễn Đại (B) | `2A202603072` | Annotator c2 / Data Engineer | Tạo task và gán nhãn state + landmark (kể cả `g01-c2r`) cho clip `g01-c2`, gom ZIP, chạy `normalize`/`check` lượt before & after và đóng gói `submission/`. |
| Nguyễn Thanh Thản (C) | `2A202603202` | Annotator c3 | Tạo task và gán nhãn state + landmark (kể cả `g01-c3r`) cho clip `g01-c3`, phân tích ca khó che khuất và viết báo cáo. |
| Đào Quang Tuấn (D) | `2A202603194` | Reviewer / Independent Annotator | Gán độc lập bản overlap `g01-c1-r2`, rà soát toàn bộ 8 flag trong `qc/review_log.csv`, điền `qc/qc_form.csv` và phân xử bất đồng. |
