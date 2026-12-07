# BÁO CÁO DAY 21 - DRIVER MONITORING SYSTEM

Nhóm: G01

## 1. Mục tiêu

Xây dựng dữ liệu gán nhãn DMS gồm trạng thái tài xế,
sự kiện theo thời gian và landmark khuôn mặt.
Thực hiện kiểm tra tự động, review, hiệu chỉnh nhãn
và đánh giá mức độ đồng thuận giữa hai annotator.

## 2. Phạm vi dữ liệu

- 3 video, 1440 frame, 30 FPS.
- 12 ảnh landmark, tổng cộng 600 điểm.
- 7 cụm skeleton trên mỗi khuôn mặt.
- Overlap c1: 480 frame và 150 landmark points.

## 3. Kết quả QC trước và sau

| Chỉ số | Before | After v2 | Final |
|---|---:|---:|---:|
| Tổng flag | 39 | 37 | 11 |
| Blocker | 0 | 0 | 0 |
| Error | 16 | 0 | 0 |
| Review | 23 | 37 | 11 |
| BAD_GROUP | 12 | 0 | 0 |
| MISSING_DRIVER | 2 | 0 | 0 |
| EYE_AGGREGATE_MISMATCH | 2 | 0 | 0 |
| EVENT_UNKNOWN | 10 | 0 | 0 |
| UNKNOWN_NO_REASON | 13 | 10 | 10 |
| OUTSIDE_REASON | 0 | 13 | 0 |
| VISIBILITY_MIN | 0 | 13 | 0 |
| EVENT_DURATION | 0 | 1 | 1 |

Tổng flag giảm 71.79%, Error giảm từ 16 xuống 0.
Số frame chứa unknown giảm từ 1411 xuống 108,
tương ứng từ 97.99% xuống 7.50%.

Phạm vi dữ liệu giữ nguyên 1440 state frames,
600 landmark points và 12 khuôn mặt.

## 4. Phân tích ca khó

### Case 01 - Eye aggregation

Clip g01-c1, frame 140-148.

Hai mắt có trạng thái không đồng nhất, gây sai
thuộc tính eye tổng hợp. Nhóm hiệu chỉnh theo
quy tắc aggregation của guideline.

Lỗi EYE_AGGREGATE_MISMATCH không còn trong bản Final.
Tuy nhiên, một phần đoạn này vẫn cần review_reason.

### Case 02 - Occlusion

Clip g01-c3, frame 164-177.

Một mắt bị che khuất nhưng trạng thái tổng hợp
ban đầu chưa phản ánh đúng tình trạng quan sát.

Nhóm hiệu chỉnh thuộc tính eye theo guideline.
Auto QC Final không còn lỗi aggregation.

### Case 03 - Landmark grouping và visibility

Bản Before có 12 flag BAD_GROUP.

Nhóm sửa cấu trúc group của face box và 7 skeleton.
Các cụm điểm không quan sát được được xử lý lại
theo quy tắc visibility và outside.

Bản Final không còn BAD_GROUP, OUTSIDE_REASON
hoặc VISIBILITY_MIN.

### Case 04 - Partial event

Clip g01-c1, frame 468-479.

Sự kiện eyes_closed kéo dài 12 frame, tương ứng 0.4 s,
ngắn hơn ngưỡng 16 frame và chạm cuối clip.

Review Log ghi nhận đây là partial event hợp lệ.
Giữ trạng thái pending, không tính vào positive event.

## 5. Inter-Annotator Agreement

| Metric | Ban đầu | Sau hiệu chỉnh |
|---|---:|---:|
| State frame agreement | 0% | 79.17% |
| Event TP | 0 | 2 |
| Event FP | 0 | 0 |
| Event FN | 2 | 0 |
| Event F1 | 0% | 100% |
| Landmark errors | 0/150 | 0/150 |
| Landmark NME | 0.004210586 | 0.004210586 |

Sau các vòng hiệu chỉnh, nhóm loại bỏ các event
ngắn không đủ ngưỡng và cải thiện event consistency.

Event F1 sau hiệu chỉnh đạt 1.0.

State vẫn còn 100/480 frame bất đồng, chủ yếu
liên quan đến phân biệt trạng thái mắt open và half.

Không sử dụng kết quả sau hiệu chỉnh để thay thế
mức đồng thuận độc lập ban đầu hoặc accuracy.

## 6. Review và QC Decision

Review Log có 50 dòng:

- fixed: 16.
- confirmed: 33.
- false_positive: 1.

QC Form có đủ 54 mục và vượt qua kiểm tra cấu trúc CSV.

Auto QC Final còn 10 UNKNOWN_NO_REASON và
1 EVENT_DURATION.

Toolkit từng sinh quyết định Before = Rework (batch),
After = Release theo số liệu YAML nhập vào.

Tuy nhiên, số lỗi đã xác nhận theo từng tầng cần
được đối chiếu với Review Log, đặc biệt các flag
UNKNOWN_NO_REASON vẫn còn ở bản Final.

Do đó, quyết định Release chưa được xem là kết luận
chất lượng đã xác minh nếu chưa hoàn tất đối chiếu.

## 7. Hạn chế

- Quy mô dữ liệu nhỏ, chỉ gồm 3 video và 12 ảnh.
- Phần lớn dữ liệu là dữ liệu tổng hợp.
- Trạng thái mắt open/half vẫn có tính chủ quan.
- Không sử dụng gold của giảng viên để đo accuracy.
- IAA sau hiệu chỉnh không phải independent IAA.
- Auto QC flags không đồng nghĩa số lỗi nhãn thực tế.
- Kết quả chỉ có giá trị trong phạm vi bài lab.

## 8. Kết luận

Nhóm đã thực hiện pipeline gán nhãn, chuẩn hóa,
Auto QC, review, hiệu chỉnh và đánh giá IAA.

Kết quả kỹ thuật cho thấy Error giảm từ 16 xuống 0,
tổng flag giảm 71.79% và Event F1 sau hiệu chỉnh
tăng từ 0% lên 100%.

Các kết quả, quyết định review và hạn chế được
lưu trong thư mục submission để kiểm tra và tái lập.
