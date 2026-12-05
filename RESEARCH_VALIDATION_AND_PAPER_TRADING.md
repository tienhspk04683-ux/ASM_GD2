# HOSE Analytics — Research validation & paper trading

## Phạm vi bản nâng cấp
- Giữ bộ dữ liệu 43 mã đã đóng gói; dữ liệu gốc `data/processed/stock_data_processed.csv` không bị sửa.
- Dữ liệu đã xác định trong dự án là CafeF, không được ghi nhãn thành Vietstock.
- Regression dự báo `Target_Next_Return`, sau đó quy đổi thành giá dự báo `Close_t * (1 + predicted_return)`.
- Train/test chia theo `Target_Next_Date` để nhãn của train không vượt qua mốc bắt đầu test.
- Bổ sung baseline Persistence cho regression và Majority/Last Direction cho classification.
- Random Forest tuning dùng lưới nhỏ hơn, chia validation theo khối thời gian.
- KNN dùng mẫu train tối đa 3.500 dòng để hạn chế độ phức tạp tính toán.
- Mã mới chưa đủ 21 phiên được giữ trong dữ liệu staging nhưng tạm không đưa vào clustering rolling-20D.
- Trang quản lý dữ liệu đưa dữ liệu đã xác nhận vào `data/staging/additional_stock_data.csv`; các trang dùng `load_processed()` sẽ đọc chung dữ liệu này.
- Bổ sung cost-aware backtest và nhật ký Paper Trading cục bộ. Không có kết nối broker, không gửi lệnh thật.

## Chạy trên Windows
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m unittest discover -s tests -v
streamlit run app.py
```

Mở `http://localhost:8501`.

## Quy trình khuyến nghị
1. Chạy toàn bộ unit tests.
2. Mở website và kiểm tra 7 trang.
3. Vào Giai đoạn 2, chạy Regression với tuning tắt để có baseline nhanh.
4. Chạy Classification với tuning tắt.
5. Kiểm tra metrics, ROC, confusion matrix, feature importance và 20 ngày holdout.
6. Chỉ sau khi xác minh kết quả, bật GridSearchCV. Tuning có thể mất thời gian tùy cấu hình máy.
7. Chạy Paper Backtest với ngưỡng xác suất và chi phí giao dịch thận trọng.
8. Theo dõi Paper Trading; không dùng tiền thật trong giai đoạn này.

## Diễn giải kết quả
- Giá trị `Test_R2` trên panel nhiều mã có thể chịu ảnh hưởng khác biệt thang giá giữa cổ phiếu; không chỉ nhìn một chỉ số gộp. Hãy xem MAE/RMSE theo mã và kết quả return.
- Xác suất mô hình không tự động là xác suất có lãi. Cần calibration và backtest sau phí.
- Backtest hiện là mô phỏng nghiên cứu dựa trên nhãn/return có sẵn trong tập test; không đại diện cho khớp lệnh thực tế đầy đủ, chưa mô phỏng giới hạn biên độ, thanh khoản, bước giá, lô giao dịch và độ trễ dữ liệu.
- Nguồn Vietstock và 20 phiên Vietstock mới cần được nạp, xác minh riêng trước khi tuyên bố đáp ứng yêu cầu nguồn dữ liệu.
- Paper Trading không phải giao dịch thật và không kết nối tài khoản môi giới.
