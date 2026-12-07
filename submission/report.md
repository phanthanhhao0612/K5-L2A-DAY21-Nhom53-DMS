# Báo cáo chất lượng gán nhãn DMS — Day 21
**Nhóm 53 · Gói dữ liệu `day21-g01`**

**Kết luận QC.** Gói `day21-g01` chuyển từ `Hold` sang `Release` sau khi nhóm rà soát đủ 8/8 cảnh báo tự động và phân xử các bất đồng trên tập gán nhãn độc lập. Tỉ lệ lỗi xác nhận sau rà soát là **0,0% ở từng tầng kiểm tra**, đạt ngưỡng chấp nhận 5%. Quyết định `Release` chỉ áp dụng cho phạm vi mẫu đã kiểm.

## 1. Phạm vi dữ liệu và quy trình

Nhóm gán nhãn và kiểm soát chất lượng (QC) theo hướng dẫn `dms-lab-v1.1`, sử dụng CVAT `2.81.0` và `dms_lab 1.1.0`.

| Clip | Modality | Kịch bản | Nội dung chính |
|---|---|---|---|
| `g01-c1` | `synthetic_rgb` | `fatigue` | Buồn ngủ, nhắm mắt kéo dài và ngáp |
| `g01-c2` | `simulated_gray` | `distraction` | Quay đầu, nhìn lệch, nhìn điện thoại hoặc cụm đồng hồ, có đoạn che khuất ngắn |
| `g01-c3` | `synthetic_rgb` | `occlusion` | Che khuất bởi khẩu trang, tay hoặc kính râm, kèm mờ chuyển động |

Ba clip tổng hợp trong cabin có thời lượng 16 giây mỗi clip, tốc độ khung hình cố định 30 fps và 480 khung hình mỗi clip, tương ứng **1.440 khung hình được gán nhãn trạng thái**.

Tập landmark gồm **12 ảnh**, trong đó có 9 ảnh tổng hợp trích từ ba clip và 3 ảnh người thật từ tập LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`). Mỗi ảnh có một hộp `face` với `role=driver` và 7 cụm skeleton thuộc cùng một group, với tổng cộng 50 điểm mỗi ảnh và **600 điểm landmark** trên toàn tập.

Các tệp ZIP xuất từ CVAT chỉ chứa dữ liệu gán nhãn. Nhóm đã loại bỏ hai trường `<owner>` và `<assignee>` trước khi chạy `normalize` và `check`.

## 2. Kết quả kiểm soát chất lượng

Nhóm tính tỉ lệ lỗi xác nhận riêng cho từng tầng, theo mẫu số `sample_n` tương ứng.

| Tầng kiểm tra | Mẫu số (`sample_n`) | Cảnh báo `before` | Cảnh báo `after` | Lỗi xác nhận sau rà soát |
|---|---:|---|---|---:|
| `A_state_frames` | 1.440 khung hình | 0 `error`, 0 `review` | 0 `error`, 0 `review` | 0/1.440 (0,0%) |
| `A_landmark_points` | 600 điểm trên 12 ảnh | 0 `error`, 7 `review` (`VISIBILITY_MIN`) | 0 `error`, 7 `review` (`VISIBILITY_MIN`) | 0/600 (0,0%) |
| `B_events` | 4 sự kiện, gồm 3 `confirmed` và 1 `pending` | 0 `error`, 1 `review` (`EVENT_DURATION`) | 0 `error`, 1 `review` (`EVENT_DURATION`) | 0/4 (0,0%) |

Ở cả hai lượt, `dms_lab check` ghi nhận **0 `blocker`, 0 `error` và 8 cảnh báo `review`**. Người rà soát D đã kiểm tra thủ công đủ 8/8 cảnh báo và ghi lại bằng chứng theo job, khung hình và vùng tọa độ hoặc pixel trong `qc/review_log.csv`. Cả tám cảnh báo được kết luận là `false_positive` vì nhãn đáp ứng hướng dẫn `dms-lab-v1.1`.

Theo `qc/qc_summary.json`, lượt `before` ở trạng thái `Hold` do tám cảnh báo chưa được rà soát và các bất đồng trên tập gán nhãn độc lập chưa được phân xử. Sau khi hoàn tất rà soát, đo đồng thuận trên `g01-c1-r2` và phân xử bất đồng, nhóm ghi nhận `reference_ok: true` và `review_complete: true`. Cả ba tầng đều đạt ngưỡng tỉ lệ lỗi xác nhận ≤ 5%, nên gói dữ liệu được chuyển sang `Release`.

## 3. Các ca khó và cách xử lý

### `g01-c1` · Sự kiện chạm biên clip và trạng thái mắt bất đối xứng

- **Nhắm mắt ở cuối clip.** Hai mắt đều có nhãn `closed` ở khung 468–479, kéo dài 12 khung hình (0,40 giây), dưới ngưỡng 16 khung hình (hơn 0,5 giây). Vì đoạn này bị cắt ở cuối clip (`partial_end=1`), nhóm gán `eyes_closed_event=true` và `review_reason=partial_event` theo mục 4.2. Công cụ ghi nhận `status=pending` và sinh cảnh báo `EVENT_DURATION-af1e991e14`. Người rà soát xác nhận giữ nhãn và trạng thái `pending`. Sự kiện này được loại khỏi số sự kiện dương tính.
- **Mắt bất đối xứng.** Các khung 140–147 và 190–192, tổng cộng 11 khung hình, được gán `eye=unknown` và `review_reason=asymmetric`, đồng thời ghi vào `unknown.csv`.
- **Ngáp dưới ngưỡng.** Đoạn `mouth=yawn` kéo dài 29 khung hình. `yawn_event` yêu cầu tối thiểu 30 khung hình (1,00 giây).

### `g01-c2` · Ảnh xám mô phỏng và đích nhìn không rõ

- **Modality.** `clips.csv` ghi `modality=simulated_gray`, đúng với nguồn dữ liệu ảnh xám mô phỏng.
- **Che khuất ngắn.** Tại khung 118–125, nhóm gán `eye=occluded` và `mouth=occluded`. Các trường `head`, `gaze` và `events` được gán `unknown` với `review_reason=occlusion`.
- **Đích nhìn mơ hồ.** Nhóm gán `gaze=other` và `review_reason=ambiguous_target` cho 25 khung hình có hướng nhìn quan sát được nhưng chưa đủ căn cứ xác định đích.

### `g01-c3` · Che khuất và ngưỡng thời lượng

- **Trạng thái bị che khuất.** Có 44 khung hình mang nhãn `eye=occluded` và 63 khung hình mang nhãn `mouth=occluded`. Nhóm gán `unknown` cho `yawn_event` tại khung 70–99 và 349–381, cũng như cho `eyes_closed_event` tại khung 164–177 và 217–246.
- **Sự kiện sát ngưỡng.** Đoạn nhắm mắt kéo dài 15 khung hình, dưới ngưỡng 16 khung hình để tạo `eyes_closed_event`. Đoạn ngáp tại khung 282–311 kéo dài đúng 30 khung hình (1,00 giây) và tạo một `yawn_event` có trạng thái `confirmed`.
- **Landmark bị tay che.** Trên ảnh `g01-c3_f00170.png`, tay che hoàn toàn mắt trái (`mattrai`). Nhóm đặt 8 điểm là `occluded` với `visibility_reason=hand` vì vẫn có căn cứ suy ra hình dạng mắt từ mắt phải và các khung hình lân cận. Người rà soát kết luận cảnh báo `VISIBILITY_MIN-bac52473f4` là `false_positive`.

### Ảnh người thật từ LaPa

| Ảnh | Trường hợp | Quyết định gán nhãn |
|---|---|---|
| `g01-c1r` | Mặt quay nghiêng, sống mũi và gọng kính che vùng phía xa | Gán `occluded` và `visibility_reason=pose` cho 13 điểm thuộc `longmayphai` và `matphai`. |
| `g01-c2r` | Tròng kính râm che hai mắt, viền trên của gọng che lông mày | Gán `outside` và `visibility_reason=sunglasses` cho 16 điểm mắt do thiếu căn cứ xác định vị trí. Gán `occluded` cho 10 điểm lông mày dựa trên viền gọng. |
| `g01-c3r` | Tóc mái che hai lông mày | Gán `occluded` và `visibility_reason=hair` cho 10 điểm lông mày dựa trên vệt mờ phía trên gọng kính. |

Người rà soát xác nhận cả sáu cảnh báo `VISIBILITY_MIN` trên ảnh LaPa là `false_positive`.

## 4. Gán nhãn độc lập và phân xử bất đồng

Đào Quang Tuấn (D, mã `2A202603194`) gán nhãn độc lập cho tập `g01-c1-r2`, gồm 480 khung hình trạng thái và 4 ảnh landmark (`f00024`, `f00143`, `f00292`, `g01-c1r`). Nhóm so sánh trên phần giao của hai tập và lưu kết quả vào `qc/agreement.json`.

```bash
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

| Tầng so sánh | Mẫu chung | Chỉ số đồng thuận | Bất đồng ghi nhận |
|---|---:|---|---|
| **Trạng thái** (`g01-c1`) | 480 khung hình | `frame_error_rate = 0,625%`, tương ứng đồng thuận 99,375%. `kappa(eye_left) = 0,9802`. | Tại khung 190–192, hai bản khác nhau ở `eye_left` (`closed` và `half`) và `eye` (`unknown` và `half`). |
| **Sự kiện** (`g01-c1`) | 2 `confirmed`, 1 `pending` | `TP=2`, `FP=0`, `FN=0`, `F1=1,000`, `tIoU=1,0`, `boundary_violations=0`. | Hai bản thống nhất hai sự kiện tại khung 18–33 và 278–293, đồng thời giữ đoạn 468–479 ở trạng thái `pending`. |
| **Landmark** (`g01-c1` và `g01-c1r`) | 200 điểm trên 4 ảnh | `NME = 0,0171` (1,71% khoảng cách liên mắt, IOD). Có 159/200 điểm nằm trong dung sai tọa độ 5 px. | Tổng cộng 50 điểm bất đồng. Trong đó, 13 điểm lệch nhãn visibility, 41 điểm lệch tọa độ trên 5 px và 4 điểm thuộc cả hai nhóm. |

Nhóm xử lý các bất đồng như sau.

1. **Trạng thái mắt tại khung 190–192.** Nhóm đối chiếu trực tiếp khe mi trên ba khung hình chuyển tiếp. Độ mở mắt trái dưới 20%, trong khi mắt phải vẫn ở mức `half`. Theo mục 4.1, nhóm giữ nhãn của bản `c1` gồm `eye_left=closed`, `eye=unknown` và `review_reason=asymmetric`.
2. **Visibility trên ảnh `g01-c1r`.** Bản `c1-r2` gán `visible` cho 13 điểm thuộc `matphai` và `longmayphai`. Khi đối chiếu góc nghiêng, nhóm xác nhận sống mũi và gọng kính che vùng phía xa. Nhóm giữ `occluded` và `visibility_reason=pose` theo bản `c1`, nhất quán với quyết định trong `qc/review_log.csv`.
3. **Tọa độ landmark.** Trong 41 điểm lệch trên 5 px, bất đồng tập trung ở `longmaytrai` (11 điểm), `songmui` (9 điểm) và `moingoai` (8 điểm). Sai lệch lớn nhất trên các ảnh tổng hợp nằm trong khoảng 8,58–9,46 px và đạt 15,62 px trên `g01-c1r`. Các khác biệt chủ yếu đến từ cách đặt điểm trung gian ở các vị trí ¼, ½ và ¾. Sau khi đối chiếu quy tắc chia đều tại mục 4.3, nhóm giữ tọa độ của bản `c1`.

## 5. Hạn chế

- **Tính đại diện.** Ba clip sử dụng khuôn mặt hoạt hình và chỉ dài 16 giây mỗi clip. Bộ mẫu phản ánh hạn chế các biến thiên ánh sáng trong cabin thật, đồng thời thời lượng mỗi clip thấp hơn cửa sổ PERCLOS 60 giây được đề cập trong báo cáo. Kết quả QC chỉ áp dụng cho mẫu đã kiểm. Đánh giá sản phẩm và Euro NCAP nằm ngoài phạm vi.
- **Modality.** Ảnh xám mô phỏng trong `g01-c2` thiếu các đặc tính quang học của camera hồng ngoại gần (NIR), chẳng hạn hiệu ứng phản chiếu trên tròng kính và hình ảnh đồng tử.
- **Ảnh LaPa.** Ba ảnh người thật là ảnh đơn, thiếu ngữ cảnh thời gian và nhãn visibility gốc theo từng điểm. Việc phân biệt `occluded` và `outside` tại viền kính hoặc tóc mái vẫn phụ thuộc vào nhận định của người gán nhãn.
- **Phạm vi kiểm tra tự động.** `dms_lab check` kiểm tra cấu trúc, giá trị enum, nhóm điểm và ngưỡng thời lượng. Độ chính xác tọa độ landmark được đánh giá qua rà soát thủ công và đối chiếu với bản gán nhãn độc lập.

*Ghi chú biên tập.* Bảng QC trình bày lỗi xác nhận **sau rà soát** vì ở lượt `before`, tám cảnh báo vẫn chờ xử lý. Số liệu và quyết định QC được giữ theo bản bạn cung cấp.
