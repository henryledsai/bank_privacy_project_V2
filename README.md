# Banking data privacy and churn prediction

**Henry Le** · Python · XGBoost · Random Forest

This study uses 80,000 synthetic banking records. XGBoost predicts churn. A separate random forest checks whether the processed features still reveal a customer's home province.

**Reading the results.** The four Transformer names in the [simulation report](research_report.md) label scenarios calculated with fixed multipliers. The script trains a random forest for the attribute test. It does not run those four Transformer models or measure their speed and memory usage.

## Giới hạn nghiên cứu

Các chỉ số dự báo khách rời đi và các kịch bản mô phỏng rò rỉ dữ liệu trả lời hai câu hỏi khác nhau. Không dùng bảng xếp hạng mô phỏng để chọn mô hình triển khai. Việc thêm nhiễu Gaussian chưa xác lập ngân sách riêng tư hay chứng nhận tuân thủ pháp luật.

[Mã đánh giá](run_privacy_evaluation.py) · [Đối chiếu kết quả XGBoost](https://github.com/henryledsai/Attack-Evaluation-Agent/blob/main/baseline_vs_optimized_report.md)

## Pipeline Architecture

```
InputAgent → PIIDetectionAgent → TokenizationAgent → HashingAgent
    → PrivacyMLAgent → FeatureEngineeringAgent → ChurnPredictionAgent
    → SecureResponseAgent
```

## Multi-Agent System

| Agent | Chức năng |
|-------|-----------|
| **InputAgent** | Tải và kiểm tra dữ liệu đầu vào |
| **PIIDetectionAgent** | Phát hiện cột PII (cơ bản, ID, tài chính) |
| **TokenizationAgent** | Thay thế PII text bằng token UUID |
| **HashingAgent** | Hash SHA-256 + salt cột ID, xóa cột gốc |
| **DeTokenizationAgent** | Khôi phục dữ liệu gốc từ token_map |
| **PrivacyMLAgent** | Thêm nhiễu Gaussian |
| **FeatureEngineeringAgent** | Tạo feature cho churn prediction |
| **ChurnPredictionAgent** | Train XGBoost model |
| **SecureResponseAgent** | Trả response an toàn (không chứa PII) |

## Kỹ thuật bảo mật

- **PII Tokenization**: Thay thế giá trị PII bằng UUID token
- **SHA-256 Salted Hashing**: Hash cột ID với salt, xóa cột gốc
- **Thêm nhiễu**: Thêm Gaussian noise vào dữ liệu tài chính nhạy cảm
- **PII Column Removal**: Xóa hoàn toàn cột PII gốc trước khi train
- **Security Verification**: Kiểm tra bảo mật trước khi đưa dữ liệu vào model

## Dataset

Vietnam Bank Churn Dataset 2025
Kaggle: https://www.kaggle.com/datasets/tranhuunhan/vietnam-bank-churn-dataset-2025

## Kết quả (Optimized Model — F2-score objective)

| Metric | Giá trị |
|--------|---------:|
| Accuracy | 0.6996 |
| Precision | 0.3642 |
| Recall | **0.8976** |
| F1-Score | 0.5182 |
| F2-Score | 0.6943 |
| ROC-AUC | 0.8558 |
| PR-AUC | 0.5391 |
| Threshold | 0.29 |

> Ưu tiên **Recall** và **F2-score** do bài toán churn cần phát hiện tối đa khách hàng có nguy cơ rời bỏ.
> Optuna tối ưu F2-score (beta=2) với scale_pos_weight trong [2.0, 8.0].

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, XGBoost


## Chạy cục bộ

Dùng môi trường Python riêng và chạy từ thư mục gốc của dự án. Lệnh dưới tạo một giá trị ngẫu nhiên cho phiên làm việc hiện tại.

```bash
python -m pip install -r requirements.txt
export HASH_SALT="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python main.py
```

Trên Windows PowerShell, thay dòng `export` bằng lệnh sau trước khi chạy `python main.py`.

```powershell
$env:HASH_SALT = python -c "import secrets; print(secrets.token_hex(32))"
```

Mỗi lần chạy tạo lại cặp tệp `output/secured_data.csv` và `output/secure_mapping.json`. Bảng ánh xạ cho phép khôi phục thông tin gốc. Giữ tệp này ở máy cá nhân, không đưa lên Git hoặc gửi kèm kết quả. Chỉ dùng dữ liệu mô phỏng. Không dùng dữ liệu khách hàng thật.
