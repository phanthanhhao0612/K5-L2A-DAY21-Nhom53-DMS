# Báo cáo chất lượng gán nhãn DMS — Day 21 (Nhóm 53 · `day21-g01`)

## 1. Phạm vi dữ liệu và quy trình

Nhóm thực hiện gán nhãn và kiểm soát chất lượng (QC) trên gói `day21-g01` theo guideline `dms-lab-v1.1` (CVAT `2.81.0`, `dms_lab 1.1.0`), gồm:

* **3 video tổng hợp trong cabin** (16 s, CFR 30 fps, 480 frame/clip = **1.440 frame state**):
  * `g01-c1` (`synthetic_rgb`, kịch bản `fatigue`): buồn ngủ, nhắm mắt kéo dài, ngáp.
  * `g01-c2` (`simulated_gray`, kịch bản `distraction`): quay đầu, nhìn lệch/điện thoại/cụm đồng hồ, có đoạn che khuất ngắn.
  * `g01-c3` (`synthetic_rgb`, kịch bản `occlusion`): che khuất bởi khẩu trang, tay, kính râm và mờ chuyển động.
* **12 ảnh landmark** (9 ảnh tổng hợp từ 3 clip + 3 ảnh người thật từ tập LaPa: `g01-c1r`, `g01-c2r`, `g01-c3r`), mỗi ảnh gồm 1 box `face` (`role=driver`) và 7 cụm skeleton **50 điểm** cùng một group = **600 điểm landmark**.

Toàn bộ file ZIP xuất từ CVAT đều là annotations-only (không kèm ảnh), đã làm sạch thông tin cá nhân (`<owner>`, `<assignee>`) trước khi chạy `normalize` và `check`.

## 2. Số liệu kiểm soát chất lượng trước / sau

Các chỉ số được tính tách biệt theo từng tầng mẫu số (không cộng gộp frame, điểm landmark và event):

| Tầng kiểm tra | Mẫu số (`sample_n`) | Lượt `before` (flag tự động / lỗi xác nhận) | Lượt `after` (flag tự động / lỗi xác nhận) | Tỉ lệ lỗi xác nhận |
|---|---:|---|---|---:|
| `A_state_frames` | 1.440 frame | 0 error, 0 review / 0 lỗi | 0 error, 0 review / 0 lỗi | 0,0% |
| `A_landmark_points` | 600 điểm (12 ảnh) | 0 error, 7 review (`VISIBILITY_MIN`) / 0 lỗi | 0 error, 7 review (`VISIBILITY_MIN`) / 0 lỗi | 0,0% |
| `B_events` | 4 event (3 confirmed, 1 pending) | 0 error, 1 review (`EVENT_DURATION`) / 0 lỗi | 0 error, 1 review (`EVENT_DURATION`) / 0 lỗi | 0,0% |

* **Kết quả `dms_lab check`:** cả hai lượt đều đạt **0 blocker, 0 error, 8 flag `review`** (`1 EVENT_DURATION`, `7 VISIBILITY_MIN`).
* **Kết quả review (`qc/review_log.csv`):** reviewer `D` đã kiểm tra thủ công đủ **8/8 flag** kèm bằng chứng cụ thể (job, frame, vùng tọa độ/pixel) và xác nhận cả 8 đều là `false_positive` (nhãn đã tuân thủ đúng guideline `dms-lab-v1.1`, không cần sửa sai lệch nhãn).
* **Quyết định QC (`qc/qc_summary.json`):** Lượt `before` ở trạng thái **`Hold`** (chưa review 8 flag và chưa phân xử overlap). Sau khi review xong 8/8 flag, đo đồng thuận độc lập `c1-r2` và phân xử bất đồng (`reference_ok: true`, `review_complete: true`), tỉ lệ lỗi xác nhận ở cả 3 tầng đều là `0,0% ≤ 5%` → đạt quyết định **`Release`** trên phạm vi mẫu đã kiểm (không phải tuyên bố chất lượng sản phẩm / Euro NCAP).

## 3. Phân tích các ca khó và cách xử lý

1. **Sự kiện chạm biên cuối clip và mắt bất đối xứng (`g01-c1`):**
   * Frame 468–479 có `eye_left=closed`, `eye_right=closed` (12 frame = 0,40 s < ngưỡng 16 frame / >0,5 s) nhưng bị cắt bởi biên cuối clip (`partial_end=1`). Nhóm đặt `eyes_closed_event=true` kèm `review_reason=partial_event` đúng mục 4.2; công cụ gắn `status=pending` và sinh flag `EVENT_DURATION-af1e991e14`, reviewer xác nhận giữ nguyên (không tính là positive).
   * Hai khoảng nháy mắt bất đối xứng (frame 140–147 và 190–192, tổng 11 frame) được gắn `eye=unknown` + `review_reason=asymmetric`, ghi nhận trong `unknown.csv`.
   * Đoạn `mouth=yawn` dài 29 frame (< ngưỡng 30 frame / 1,0 s) không tạo `yawn_event`, tránh false positive.
2. **Modality xám mô phỏng và ánh nhìn mơ hồ (`g01-c2`):**
   * Clip `g01-c2` có `modality=simulated_gray` được giữ trung thực trong `clips.csv` (không gắn nhầm thành NIR).
   * Khoảng che khuất frame 118–125 (8 frame) được đánh `eye=occluded`, `mouth=occluded`, `head/gaze/events=unknown` + `review_reason=occlusion`, không suy đoán trạng thái.
   * 25 frame hướng nhìn không rõ đích được gắn `gaze=other` + `review_reason=ambiguous_target`.
3. **Che khuất nặng và ngưỡng thời lượng (`g01-c3`):**
   * Che khuất bởi khẩu trang, tay, kính râm khiến 44 frame `eye=occluded`, 63 frame `mouth=occluded`; các khoảng event bị che (`yawn_event` frame 70–99, 349–381; `eyes_closed_event` frame 164–177, 217–246) đều được đặt `unknown`.
   * Đoạn mắt nhắm 15 frame (< 16 frame) không tạo `eyes_closed_event`; đoạn ngáp 30 frame (282–311, 1,00 s) tạo đúng 1 `yawn_event` (`confirmed`).
   * Trên ảnh anchor `g01-c3_f00170.png`, tay che hoàn toàn mắt trái (`mattrai`): 8 điểm được đặt `occluded` + `visibility_reason=hand` vì hình dạng mắt vẫn suy luận có căn cứ từ mắt phải và các frame lân cận (`VISIBILITY_MIN-bac52473f4` → `false_positive`).
4. **Ảnh người thật LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`):**
   * `g01-c1r` (quay nghiêng): 13 điểm ở cụm `longmayphai` và `matphai` khuất sau sống mũi/gọng kính → đặt `occluded` + `visibility_reason=pose`.
   * `g01-c2r` (kính râm): 16 điểm hai mắt sau tròng tối mất căn cứ → đặt `outside` + `visibility_reason=sunglasses`; 10 điểm lông mày sau viền trên gọng → đặt `occluded` theo viền gọng.
   * `g01-c3r` (tóc mái che): 10 điểm hai lông mày đặt `occluded` + `visibility_reason=hair` theo vệt mờ phía trên gọng kính.
   * Cả 6 flag `VISIBILITY_MIN` trên ảnh LaPa đều xuất phát từ đặc thù che khuất thật và đã được reviewer kiểm chứng hợp lệ.

## 4. Gán nhãn độc lập và phân xử bất đồng (`g01-c1-r2`)

Thành viên Đào Quang Tuấn (D — `2A202603194`) thực hiện gán tay độc lập tập overlap `g01-c1-r2` (video state 480 frame và 4 ảnh landmark gồm `f00024`, `f00143`, `f00292`, `g01-c1r`). Kết quả `python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json`:

| Tầng so sánh (`--intersect`) | Mẫu chung | Chỉ số đồng thuận | Bất đồng ghi nhận |
|---|---:|---|---|
| **State** (`g01-c1`) | 480 frame | `frame_error_rate = 0,625%` (đồng thuận 99,375%), `kappa(eye_left) = 0,9802` | 3 frame (`190–192`) lệch `eye_left` (`closed` vs `half`) và `eye` (`unknown` vs `half`). |
| **Events** (`g01-c1`) | 2 confirmed (+1 pending) | `TP=2, FP=0, FN=0, F1 = 1,000`, `tIoU = 1,0`, `boundary_violations = 0` | 0 bất đồng về số sự kiện và biên `start`/`end` (`18–33`, `278–293`; cùng giữ `468–479` là `pending`). |
| **Landmarks** (`g01-c1` + `g01-c1r`) | 200 điểm (4 ảnh) | `NME = 0,0171` (1,71% IOD), `159/200` trong dung sai tọa độ | 50 điểm bất đồng: 13 điểm lệch visibility trên `g01-c1r` (`occluded` vs `visible`) và 41 điểm lệch tọa độ >5 px (4 điểm trùng nhóm visibility). |

**Cách phân xử bất đồng (Adjudication):**
1. **State (frame 190–192):** Hai người bất đồng ở ranh giới ngưỡng `half` (20–80%) vs `closed` (≥80%) cho mắt trái. Nhóm đối chiếu trực tiếp pixel khe mi ở 3 frame chuyển tiếp (độ mở mắt trái <20% trong khi mắt phải ở mức `half`) và thống nhất giữ nhãn `c1` (`eye_left=closed`, `eye=unknown`, `review_reason=asymmetric`) theo đúng mục 4.1.
2. **Landmark visibility trên ảnh thật `g01-c1r` (13 điểm `matphai` & `longmayphai`):** Bản `c1-r2` đặt `visible`, bản `c1` đặt `occluded` (`visibility_reason=pose`). Nhóm kiểm tra lại góc nghiêng mặt thật (sống mũi và gọng kính che cụm phía xa) và thống nhất giữ `occluded` + `pose` của `c1`, đồng bộ với quyết định trong `qc/review_log.csv`.
3. **Landmark tọa độ (41 điểm lệch >5 px, lớn nhất 8,58–9,46 px trên ảnh tổng hợp và 15,62 px trên `g01-c1r`):** Tập trung chủ yếu ở `longmaytrai` (11 điểm), `songmui` (9 điểm), `moingoai` (8 điểm) do khác nhau nhẹ khi chia đều các điểm trung gian ¼, ½, ¾. `NME = 0,0171` cho thấy hình học tổng thể rất sát; nhóm đối chiếu lại tỷ lệ chia đều theo mục 4.3 và chốt giữ tọa độ bản `c1`.

## 5. Hạn chế

* **Tính đại diện của dữ liệu:** 3 video là dữ liệu tổng hợp (khuôn mặt hoạt hình) dài 16 s; không phản ánh đủ nhiễu ánh sáng cabin thật, độ dài 16 s không đủ tính PERCLOS chuẩn 60 s và **không** được diễn giải thành đánh giá sản phẩm hay chuẩn Euro NCAP.
* **Modality:** `g01-c2` là ảnh xám mô phỏng (`simulated_gray`), thiếu đặc tính quang học của camera hồng ngoại gần (NIR) thật như phản chiếu tròng kính hay đồng tử.
* **Ảnh thật LaPa:** Là ảnh đơn đời thường (không có chuỗi thời gian) và bộ dữ liệu gốc không có nhãn visibility từng điểm; việc phân biệt `occluded` vs `outside` ở vùng viền kính/tóc mái vẫn phụ thuộc cảm quan người gán.
* **Phạm vi kiểm tra tự động:** `dms_lab check` kiểm tra tính hợp lệ cấu trúc, enum, nhóm điểm và ngưỡng thời lượng, không tự xác minh độ chính xác tọa độ pixel của landmark; chất lượng tọa độ phụ thuộc vào bước review thủ công và đối chiếu độc lập.
