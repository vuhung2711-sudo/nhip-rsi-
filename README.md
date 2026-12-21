# Nhịp RSI đa khung và backtest

Công cụ tham khảo cá nhân để học cách đọc nhịp RSI trên nhiều khung (M, W, 3D, 2D, D, H12, H4, H1) và chạy thử lại các form vào lệnh từ năm 2020.

- RSI 14, đường 9 (EMA của RSI) và đường 45 (WMA của RSI), 6 trạng thái nhịp, điểm form 1-2-3.
- Lấy nến 4 giờ công khai từ Binance ngay trong trình duyệt; các khung lớn được gộp từ nến 4 giờ. Nến 1 giờ chỉ tải khi mở khung H1.
- VWAP tuần (giá (cao + thấp) / 2 theo khối lượng, tính lại từ thứ Hai 00:00 UTC) với dải ±2σ; backtest có thể đặt SL lệnh H1, H4 theo VWAP tuần.
- Vàng XAU/USD: chọn thị trường "OANDA (vàng)", dán token API OANDA của chính bạn (practice hoặc live). Token chỉ lưu trong trình duyệt của bạn và chỉ gửi thẳng tới máy chủ OANDA để đọc nến; phiên tối Chủ nhật (UTC) gộp vào thứ Hai.
- Phần backtest chạy hoàn toàn trên máy người xem.

Trang chỉ để học và tham khảo, **không phải lời khuyên đầu tư**. Trang không đặt lệnh. Với coin, trang không cần tài khoản sàn; với vàng, trang chỉ dùng token OANDA bạn tự dán để đọc nến. Kết quả quá khứ không bảo đảm tương lai.
