# Ensemble Learning Demo

Dự án nhỏ minh họa các thuật toán **Ensemble Learning** (cài đặt từ đầu kết hợp `scikit-learn` và `numpy`) trên bộ dữ liệu **Car Evaluation**, dùng làm mã nguồn demo cho bài viết blog.

## Nội dung trong `EL.ipynb`

- **Tiền xử lý dữ liệu**: One-Hot Encoding các thuộc tính phân loại, mã hóa nhãn (`unacc`, `acc`, `good`, `vgood`) và chia tập train/test (`70/30`).
- **Decision Tree**: Cây quyết định đơn lẻ làm mô hình cơ sở (baseline).
- **Bagging**: Tự cài đặt `BagggingClassifier` với lấy mẫu Bootstrap và bỏ phiếu đa số (Majority Voting).
- **AdaBoost (SAMME)**: Tự cài đặt `AdaBoost` đa lớp với cơ chế cập nhật trọng số mẫu.
- **Gradient Boosting**: Tự cài đặt `GradientBoosting` đa lớp (Softmax + cập nhật nút lá Newton-Raphson, hỗ trợ thêm tùy chọn `logitboost`).

## Cấu trúc thư mục

```text
.
├── EL.ipynb              # Notebook chứa công thức chi tiết và code minh họa
├── car_evaluation.csv    # Bộ dữ liệu Car Evaluation
└── README.md
```

## Cách chạy

1. Cài đặt các thư viện cần thiết:
   ```bash
   pip install numpy pandas scikit-learn torch jupyter
   ```
2. Mở `EL.ipynb` bằng Jupyter Notebook hoặc VS Code.
3. Cập nhật lại biến `csv_path` ở cell đầu tiên trỏ đúng đến file `car_evaluation.csv` trên máy của bạn rồi chạy lần lượt các cell.
