# Kết quả thực nghiệm nâng cao

Dự án học thuật; không dùng để ra quyết định tín dụng thực tế.

Platt fit trên validation; ngưỡng chọn trên validation riêng, giả định chi phí FN = 5 × FP. Các kết quả dưới đây đánh giá trên test.

| Bộ dữ liệu | Mô hình | ROC-AUC | PR-AUC | Average precision | Brier sau Platt |
|---|---|---:|---:|---:|---:|
| give_me_some_credit | lightgbm | 0.8566 | 0.3794 | 0.3798 | 0.0498 |
| give_me_some_credit | tabnet | 0.8464 | 0.3534 | 0.3528 | 0.0512 |
| home_credit_default_risk | lightgbm | 0.7719 | 0.2650 | 0.2652 | 0.0667 |
| home_credit_default_risk | tabnet | 0.6336 | 0.1388 | 0.1390 | 0.0727 |

## Kiểm toán theo nhóm

Phê duyệt là mô phỏng theo ngưỡng. TPR và FPR ở đây coi vỡ nợ là lớp dương. Chênh lệch là mô tả, không chứng minh nguyên nhân; nhóm dưới 30 hồ sơ bị loại khỏi chênh lệch tổng hợp.

### give_me_some_credit
- age_group: chênh lệch lớn nhất về tỷ lệ phê duyệt giữa nhóm đủ 30 hồ sơ = 0.204; xem CSV fairness để kiểm tra từng nhóm và số lượng.

### home_credit_default_risk
- age_group: chênh lệch lớn nhất về tỷ lệ phê duyệt giữa nhóm đủ 30 hồ sơ = 0.234; xem CSV fairness để kiểm tra từng nhóm và số lượng.
- gender: chênh lệch lớn nhất về tỷ lệ phê duyệt giữa nhóm đủ 30 hồ sơ = 0.074; xem CSV fairness để kiểm tra từng nhóm và số lượng.
- region_rating: chênh lệch lớn nhất về tỷ lệ phê duyệt giữa nhóm đủ 30 hồ sơ = 0.143; xem CSV fairness để kiểm tra từng nhóm và số lượng.

## Giới hạn

- TabNet chỉ dùng tối đa 20.000 mẫu train và 64 đặc trưng; đây là thử nghiệm tài nguyên giới hạn.
- Home Credit application-only chỉ dùng bảng hồ sơ chính, không có đặc trưng từ các bảng lịch sử.
- SHAP mô tả log-odds LightGBM trước Platt, không phải quan hệ nhân quả và không trực tiếp phân rã PD đã hiệu chỉnh.
- Dữ liệu lịch sử có thể chịu sai lệch lựa chọn; nhóm nhỏ có kết quả không ổn định.
