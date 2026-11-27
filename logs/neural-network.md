---
note: neural-network
type: correction-log
---

# Nhật ký chỉnh sửa: Neural network là gì

Những chỗ tôi từng nói sai hoặc mơ hồ khi được kiểm tra. Khi ôn lại ghi chú `neural-network`, agent hỏi lại các mục này trước.

## 2026-11-27
1. Nói layer đầu "chứa tất cả nơ-ron". Đúng là: layer nào cũng chứa nơ-ron, layer đầu khác ở chỗ giá trị đến từ dữ liệu đầu vào.
2. Nói trọng số dùng "để tìm câu trả lời gần 1". Đúng là: trọng số là mức đóng góp và chiều ảnh hưởng của mỗi đầu vào.
3. Nối số nơ-ron của layer sau với việc có trọng số. Đúng là: số nơ-ron do người thiết kế chọn, trọng số quyết định giá trị.
4. Nói số âm là "không liên quan", và trọng số "bật tắt" nơ-ron. Đúng là: số âm là ngược chiều, số gần 0 mới là không liên quan. Trọng số điều chỉnh mức đóng góp, không bật tắt.
5. Nói Sigmoid(0) = 0,5 vì "gần 3". Đúng là: 0 nằm giữa âm và dương, không nghiêng bên nào. Sigmoid không cắt phẳng, không bao giờ ra đúng 0 hoặc 1.
6. Cho rằng bias -3 là đủ ở ví dụ đi ra ngoài. Đúng là: ngày A ra 0 → 0,5 là lưng chừng. Cần mốc nằm giữa tổng "đủ" và "thiếu", như bias -8 ở ví dụ vận đơn.
7. Dùng trọng số âm cho yếu tố đã thỏa. Đúng là: nó kéo kết quả xuống đúng lúc cần kéo lên, nên dấu trọng số phải khớp việc yếu tố ủng hộ hay cản.
8. Tính nhầm tổng ngày B ra -6 khi "hết việc" = -4. Đúng là -4. Khi ôn: tính từng số hạng.
9. Định nghĩa bias bằng "đảm bảo" và "không bị nhiễu", chỉ nhắc phía âm. Đúng là: bias dịch ranh giới âm/dương, đủ điều kiện ra dương, thiếu ra âm. Ý này hoàn thiện nhờ khung điền chỗ trống, khi ôn cần tự nói không gợi ý.
10. Chưa từng tự nói bước cộng các tích thành tổng. Đúng là: tổng của (trọng số × đầu vào), cộng bias, rồi qua Sigmoid. Khi ôn: tự nói đủ chuỗi này.
11. Khái quát "luôn nằm trong 0 → 1" và "nối với tất cả nơ-ron phía trước". Đúng là: chỉ đúng với Sigmoid và fully connected layer (xem mục Bổ sung).
