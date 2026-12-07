# BÁO CÁO DAY 21 – DRIVER MONITORING SYSTEM (DMS)

**Nhóm:** G01  
**Lớp:** L2A  
**Số thành viên:** 2  
**Guideline:** dms-lab-v1.1  
**Toolkit:** dms_lab v1.1.0  
**Repository:** https://github.com/TranDHoa/K5-L2A-Track2-DAY21-G01-DMS

## 1. Mục tiêu

Xây dựng bộ dữ liệu gán nhãn Driver Monitoring System (DMS), bao gồm trạng thái tài xế, sự kiện theo thời gian và landmark khuôn mặt.

Thực hiện quy trình kiểm soát chất lượng dữ liệu hoàn chỉnh:

Annotation → Export → Normalize → Auto QC → Human Review → Rework → IAA → QC Decision → Submission.

Các mục tiêu chính:

- Gán nhãn đúng cấu trúc và guideline.
- Phát hiện, phân tích và xử lý lỗi gán nhãn.
- Đánh giá mức độ đồng thuận giữa hai annotator.
- Đảm bảo khả năng tái lập kết quả từ các file annotation đã xuất.

## 2. Phạm vi dữ liệu

| Hạng mục | Số lượng |
|---|---:|
| Video | 3 |
| Frame mỗi video | 480 |
| FPS | 30 |
| Tổng State frame | 1.440 |
| Ảnh landmark tổng hợp | 9 |
| Ảnh landmark thật | 3 |
| Tổng ảnh landmark | 12 |
| Skeleton mỗi khuôn mặt | 7 |
| Landmark mỗi khuôn mặt | 50 |
| Tổng Landmark | 600 |
| State frame overlap | 480 |
| Landmark overlap | 150 |
| ZIP annotation | 14 |

### Phân công công việc

| Thành viên | Công việc |
|---|---|
| TV1 – Trần Đức Hòa | Gán nhãn State và Landmark c1, c2; thực hiện QC, chuẩn hóa dữ liệu, tổng hợp kết quả và đóng gói bài nộp. |
| TV2 - Vũ Thị Thu Huyền | Gán nhãn State và Landmark c3; gán overlap c1-r2; tham gia review và hiệu chỉnh dữ liệu. |

## 3. Kết quả Auto QC trước và sau hiệu chỉnh

### 3.1. Tổng hợp kết quả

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

### 3.2. Mức độ cải thiện

| Chỉ số | Before | Final | Cải thiện |
|---|---:|---:|---:|
| Tổng flag | 39 | 11 | Giảm 71,79% |
| Error | 16 | 0 | Giảm 100% |
| Unknown frames | 1.411 | 108 | Giảm 92,35% |
| Tỷ lệ unknown | 97,99% | 7,50% | Giảm 90,49 điểm phần trăm |
| State frames | 1.440 | 1.440 | Giữ nguyên |
| Landmark points | 600 | 600 | Giữ nguyên |
| Landmark faces | 12 | 12 | Giữ nguyên |
| Event không pending | 0 | 3 | Tăng 3 |
| Event pending | 0 | 1 | Tăng 1 |

Sau quá trình hiệu chỉnh, toàn bộ flag mức Error đã được loại bỏ mà không làm giảm số lượng dữ liệu.

Bản Final không còn Blocker hoặc Error tự động. Tuy nhiên, vẫn còn 11 flag mức Review cần được xử lý thông qua Human Review.

Auto QC flags là các yêu cầu kiểm tra, không mặc định tương đương với số lỗi nhãn thực tế.

## 4. Phân tích các trường hợp khó

### Case 01 – Eye aggregation

- Clip: g01-c1.
- Frame: 140–148.
- Rule: EYE_AGGREGATE_MISMATCH.

Hai mắt có trạng thái không đồng nhất, dẫn đến thuộc tính eye tổng hợp không phù hợp với guideline.

Nhóm hiệu chỉnh trạng thái eye theo quy tắc aggregation.

**Kết quả:** Bản Final không còn EYE_AGGREGATE_MISMATCH. Tuy nhiên, đoạn frame 140–147 vẫn còn cảnh báo UNKNOWN_NO_REASON do thiếu lý do cho trạng thái unknown.

**Bài học:** Trạng thái tổng hợp phải nhất quán với trạng thái từng mắt. Khi không thể kết luận chắc chắn, cần sử dụng unknown và bổ sung review_reason phù hợp.

### Case 02 – Occlusion

- Clip: g01-c3.
- Frame: 164–177.
- Rule: EYE_AGGREGATE_MISMATCH.

Một mắt bị che khuất nhưng trạng thái eye tổng hợp ban đầu chưa phản ánh đúng tình trạng quan sát.

Nhóm hiệu chỉnh thuộc tính eye theo guideline.

**Kết quả:** Auto QC Final không còn lỗi aggregation.

**Bài học:** Không suy đoán trạng thái của mắt khi không có đủ bằng chứng quan sát.

### Case 03 – Landmark grouping và visibility

Bản Before có 12 flag BAD_GROUP do cấu trúc group của face box và các skeleton chưa chính xác.

Trong quá trình hiệu chỉnh, nhóm xử lý:

- Group face box với 7 cụm skeleton.
- Cấu trúc landmark và point ID.
- Trạng thái visibility của điểm.
- Các trường hợp outside và điểm không quan sát được.

**Kết quả:** Bản Final không còn BAD_GROUP, OUTSIDE_REASON hoặc VISIBILITY_MIN.

Tổng số landmark vẫn giữ nguyên 600 điểm.

**Bài học:** Cần kiểm tra cấu trúc group, point ID và visibility trước khi hoàn thành annotation. Việc không còn flag visibility chưa tự chứng minh mọi tọa độ landmark đều chính xác.

### Case 04 – Partial event

- Clip: g01-c1.
- Frame: 468–479.
- Event: eyes_closed.
- Thời lượng: 12 frame, tương đương 0,4 giây.
- partial_end: 1.

Event ngắn hơn ngưỡng 16 frame và bị giới hạn bởi điểm kết thúc video.

Review Log ghi nhận đây là partial event hợp lệ.

**Quyết định:** Giữ trạng thái pending, không tính vào positive event đã xác nhận.

**Bài học:** Không loại bỏ hoặc kéo dài sự kiện chỉ để vượt qua kiểm tra tự động. Cần phân biệt sự kiện không đủ thời lượng với sự kiện bị cắt bởi biên clip.

## 5. Inter-Annotator Agreement (IAA)

### 5.1. Phạm vi đánh giá

IAA được thực hiện trên clip overlap g01-c1:

- 480 State frame.
- 3 ảnh landmark.
- 150 Landmark point.

### 5.2. Kết quả trước và sau hiệu chỉnh

| Metric | Ban đầu | Sau hiệu chỉnh |
|---|---:|---:|
| State frame agreement | 0% | 79,17% |
| State frame disagreement | 100% | 20,83% |
| Event TP | 0 | 2 |
| Event FP | 0 | 0 |
| Event FN | 2 | 0 |
| Event F1 | 0% | 100% |
| Landmark errors | 0/150 | 0/150 |
| Landmark NME | 0,004210586 | 0,004210586 |

### 5.3. Quá trình cải thiện Event F1

| Giai đoạn | TP | FP | FN | Event F1 |
|---|---:|---:|---:|---:|
| Ban đầu | 0 | 0 | 2 | 0% |
| Hiệu chỉnh lần 1 | 2 | 2 | 0 | 66,67% |
| Hiệu chỉnh lần 2 | 2 | 1 | 0 | 80% |
| Hiệu chỉnh cuối | 2 | 0 | 0 | 100% |

Nhóm cải thiện tính nhất quán của event bằng cách xử lý các sự kiện ngắn không đủ ngưỡng và hiệu chỉnh thuộc tính event.

### 5.4. Phân tích kết quả

Sau hiệu chỉnh:

- 380/480 frame đồng thuận theo phép so sánh State.
- 100/480 frame vẫn còn bất đồng.
- Event Precision, Recall và F1 đạt 100% trên hai event được so sánh.
- 150/150 landmark nằm trong dung sai kiểm tra.
- Landmark NME đạt khoảng 0,421%.

Bất đồng State chủ yếu liên quan đến việc phân biệt trạng thái mắt open và half.

Kết quả Event F1 100% được ghi nhận sau hiệu chỉnh, không phải kết quả gán nhãn độc lập ban đầu và không đại diện cho Accuracy trên gold standard.

Các kết quả IAA ban đầu và sau hiệu chỉnh được lưu riêng để minh bạch quá trình cải thiện.

## 6. Human Review và QC Decision

### 6.1. Review Log

Review Log gồm 50 dòng:

| Status | Số lượng |
|---|---:|
| fixed | 16 |
| confirmed | 33 |
| false_positive | 1 |
| Tổng | 50 |

Kết quả kiểm tra cấu trúc:

- Review Log invalid: 0.
- Final flags missing from Review Log: 0.
- QC Form: 54/54 mục.
- QC Form incomplete: 0.
- Missing QC items: 0.

Các kết quả trên xác nhận tính đầy đủ về cấu trúc hồ sơ, không đồng nghĩa tất cả tiêu chí chất lượng đều đạt.

### 6.2. Phân tích các lỗi còn lại

Auto QC Final còn 11 flag:

| Rule | Số lượng | Hướng xử lý |
|---|---:|---|
| UNKNOWN_NO_REASON | 10 | Rework thuộc tính review_reason |
| EVENT_DURATION | 1 | Giữ pending theo quyết định review |

Mười flag UNKNOWN_NO_REASON liên quan đến các khoảng frame sau khi loại bỏ trùng lặp:

| Clip | Số frame liên quan |
|---|---:|
| g01-c1 | 59 |
| g01-c2 | 4 |
| g01-c3 | 78 |
| Tổng | 141 |

Tỷ lệ frame liên quan trên toàn bộ tập State:

**141 / 1.440 × 100% = 9,79%.**

QC Input After sử dụng 141 frame làm số đơn vị lỗi State, theo cách tính mỗi frame bị ảnh hưởng chỉ được đếm một lần.

Cách tính này được áp dụng cho quyết định QC với điều kiện toàn bộ các frame thuộc các khoảng trên đã được reviewer xác nhận không đạt tiêu chí tương ứng.

### 6.3. QC Decision

Theo số liệu QC Input đã cập nhật:

| Tầng QC | Sample n | Confirmed errors theo YAML | Error rate |
|---|---:|---:|---:|
| A – State frames | 1.440 | 141 | 9,79% |
| A – Landmark points | 600 | 0 | 0% |
| B – Events | 3 | 0 | 0% |

Hai giá trị 0 lỗi ở tầng Landmark và Event cần được hiểu là kết quả khai báo trong QC Input, chỉ có giá trị khi được hỗ trợ bởi phạm vi review và reference tương ứng.

| Giai đoạn | QC Decision |
|---|---|
| Before | Rework (batch), theo QC Input ban đầu |
| After | Rework (partial), dự kiến theo QC Input đã cập nhật |

Tầng State có tỷ lệ lỗi 9,79%, nằm trong khoảng trên 5% đến 10%. Do đó, cần thực hiện rework một phần đối với các khoảng frame không đạt.

Quyết định chính thức được lưu trong qc/qc_summary.json sau khi chạy lại toolkit với QC Input mới nhất.

Số lỗi State và Landmark của bản Before cần được đối chiếu thêm với Review Log để hoàn thiện phép so sánh tỷ lệ lỗi thật trước và sau.

### 6.4. Kế hoạch Rework

- Kiểm tra lại 10 khoảng cảnh báo UNKNOWN_NO_REASON.
- Bổ sung review_reason phù hợp với bằng chứng quan sát.
- Không thay unknown bằng giá trị xác định khi thiếu căn cứ.
- Kiểm tra lại tiêu chí A5 và các tiêu chí liên quan trong QC Form.
- Thực hiện lại Auto QC sau khi sửa nhãn.
- Cập nhật số lỗi đã xác nhận và sinh lại QC Decision.

Không cố gắng đạt Release bằng cách loại bỏ cảnh báo hoặc thay đổi số liệu không có bằng chứng.

## 7. Khả năng tái lập và quản trị dữ liệu

Thư mục submission bao gồm:

- Manifest dữ liệu và frame mapping.
- 6 ZIP annotation Before.
- 6 ZIP annotation After.
- 2 ZIP annotation Overlap sau hiệu chỉnh.
- Dữ liệu normalized.
- Báo cáo QC Before và After.
- Review Log và QC Form.
- QC Input và QC Summary.
- Kết quả IAA qua các giai đoạn.
- README hướng dẫn tái lập.

Pipeline sử dụng các chức năng normalize, check, compare và qc của toolkit dms_lab.

Ảnh và video gốc không được đưa vào gói submission. Việc kiểm tra quyền sử dụng dữ liệu và loại bỏ thông tin cá nhân phải được thực hiện trước khi công khai repository.

## 8. Hạn chế

- Quy mô dữ liệu nhỏ, chỉ gồm 3 video và 12 ảnh landmark.
- Phần lớn dữ liệu là dữ liệu tổng hợp.
- Phân biệt trạng thái mắt open và half vẫn có tính chủ quan.
- State frame agreement sau hiệu chỉnh mới đạt 79,17%.
- Event F1 100% chỉ được đo trên tập overlap nhỏ gồm hai event được xác nhận.
- ZIP overlap cuối là bản sau hiệu chỉnh; cần giữ riêng ZIP gán độc lập ban đầu nếu còn lưu trữ.
- Không sử dụng gold của giảng viên để đo Accuracy.
- Auto QC không thay thế Human Review.
- Số lỗi thật theo từng tầng cần có reference và bằng chứng kiểm tra tương ứng.
- Kết quả chỉ có giá trị trong phạm vi bài lab, không đại diện cho chất lượng hệ thống DMS thương mại hoặc chứng nhận Euro NCAP.

## 9. Kết luận

Nhóm G01 đã triển khai pipeline gán nhãn Driver Monitoring System, bao gồm Annotation, Export, Normalize, Auto QC, Human Review, Rework và IAA.

Các kết quả nổi bật:

- Hoàn thành 1.440 State frame và 600 Landmark point.
- Giảm 100% flag mức Error, từ 16 xuống 0.
- Giảm 71,79% tổng số flag tự động.
- Giảm tỷ lệ unknown từ 97,99% xuống 7,50%.
- Cải thiện Event F1 từ 0% lên 100% sau hiệu chỉnh.
- Landmark NME đạt khoảng 0,421%.
- Hoàn thiện cấu trúc Review Log và QC Form.
- Đóng gói dữ liệu và kết quả phục vụ tái lập.

Bản Final đã đạt yêu cầu kiểm tra cấu trúc tự động với 0 Blocker và 0 Error. Tuy nhiên, vẫn cần rework một phần đối với các frame thiếu review_reason.

Quy trình thực nghiệm cho thấy hiệu quả của việc kết hợp Auto QC, Human Review và hiệu chỉnh guideline trong nâng cao chất lượng dữ liệu gán nhãn.

**QC Decision dự kiến: Rework (partial), theo QC Input After đã cập nhật.**
