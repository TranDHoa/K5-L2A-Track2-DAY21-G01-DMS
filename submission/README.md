# Day 21 - Driver Monitoring System (DMS)

## 1. Thông tin nhóm

- Nhóm: G01
- Số thành viên: 2
- Hệ điều hành: Windows
- Môi trường: VS Code, PowerShell, Python venv
- Python: Python 3.12.10
- CVAT: ghcr.io/thomasminh1995/cvat-vf-overlay:v2.83.1-vf.5
- Toolkit: python : usage: python -m dms_lab [-h]
At line:4 char:5
+     python -m dms_lab --version 2>&1 | Out-String
+     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (usage: python -m dm 
   s_lab [-h]:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
                         {preflight,labels,prepare,create-tasks,e
xport,normalize,check,compare,qc,demo}
                         ...
python -m dms_lab: error: the following arguments are required: 
cmd
- Guideline: dms-lab-v1.1

## 2. Phân công công việc

| Thành viên | Đóng góp |
|---|---|
| TV1 | Gán nhãn State và Landmark c1, c2; thực hiện QC, chuẩn hóa dữ liệu, tổng hợp kết quả và đóng gói bài nộp. |
| TV2 | Gán nhãn State và Landmark c3; gán Overlap c1-r2; tham gia review và hiệu chỉnh nhãn. |

## 3. Dữ liệu

- 3 video, mỗi video 480 frame, 30 FPS.
- Tổng cộng 1440 state frames.
- 12 ảnh landmark, 50 điểm mỗi ảnh.
- Tổng cộng 600 landmark points.
- Overlap: 480 state frames và 150 landmark points.
- 14 ZIP annotation: 6 Before, 6 After, 2 Overlap.

## 4. Cài đặt

Chạy từ thư mục gốc repository:

```powershell
python -m pip install -r requirements.txt
```

Đặt gói dữ liệu được cấp ở máy local theo hướng dẫn
của STUDENT_LAB.md. Không commit ảnh hoặc video gốc.

## 5. Tái lập kết quả

### Normalize và QC Before

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/submission_before
python -m dms_lab check --input work/submission_before --out submission/qc/before
```

### Normalize và QC After

```powershell
python -m dms_lab normalize --input submission/exports/after --out submission/normalized
python -m dms_lab check --input submission/normalized --out submission/qc/after
```

### IAA

```powershell
python -m dms_lab normalize --input submission/exports/overlap --out work/submission_overlap
python -m dms_lab compare --ref submission/normalized --pred work/submission_overlap --intersect --out submission/qc/agreement.json
```

### QC Decision

```powershell
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out submission/qc/qc_summary.json
```

## 6. Kết quả

| Metric | Before | After Final |
|---|---:|---:|
| Auto QC flags | 39 | 11 |
| Blocker | 0 | 0 |
| Error | 16 | 0 |
| Review | 23 | 11 |
| Unknown frames | 1411 | 108 |
| Landmark points | 600 | 600 |
| Events | 0 | 4 |

IAA sau hiệu chỉnh:

- State Agreement: 79.17%.
- Event F1: 100%.
- Landmark errors: 0/150.
- NME: 0.004210586.

agreement_initial.json lưu kết quả so sánh ban đầu.
agreement.json và agreement_final.json phản ánh kết quả
sau hiệu chỉnh, không phải phép đo độc lập ban đầu.

## 7. Minh chứng

- qc/review_log.csv: 50 dòng review.
- qc/qc_form.csv: 54 tiêu chí QC.
- qc/before/: báo cáo trước khi sửa.
- qc/after/: báo cáo sau khi sửa.
- qc/qc_summary.json: quyết định trên mẫu QC.
- report.md: phân tích kết quả và hạn chế.

## 8. Quyền dữ liệu

Nguồn và điều kiện sử dụng được đối chiếu với
data/ATTRIBUTION.md của gói dữ liệu được cấp.

Không đưa ảnh, video gốc, thông tin đăng nhập hoặc
CVAT token lên repository public.

Kết quả chỉ phục vụ bài lab, không phải chứng nhận
chất lượng hệ thống DMS thương mại.
