---
title: Neural network là gì
status: understood       # draft | understood | needs-review
created: 2026-11-27
last_verified: 2026-11-27
review_due: 2026-11-28
tags: [neural-network, nen-tang]
sources:
  - "https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&index=1"  # video tôi đã học
---

# Neural network là gì

## Giải thích của tôi
- Một nơ-ron lưu giữ một con số từ 0 → 1.
- Một mạng nơ-ron có nhiều layer:
  - Layer đầu tiên nhận dữ liệu đầu vào. Mỗi nơ-ron ứng với một phần của dữ liệu.
  - Layer cuối cùng là kết quả trả lời.
  - Các layer trung gian xử lý thông tin.

  ![Mạng nơ-ron với 784 nơ-ron ở layer đầu, 2 layer trung gian và 10 nơ-ron ở layer cuối (nhãn 0 đến 9)](../assets/neural-network-layers.png)
  *Hình minh họa, ảnh chụp từ clip nguồn (xem `sources`).*

- Một nơ-ron ở layer trung gian liên kết với tất cả nơ-ron của layer phía trước. Giá trị của nó có được bằng cách nhân từng nơ-ron phía trước với một trọng số, cộng bias, rồi đưa qua hàm Sigmoid để về lại khoảng 0 → 1.

  ![Công thức a(1) = σ(W·a(0) + b) viết dạng ma trận, bên cạnh hình hai layer nối với nhau](../assets/neural-network-formula.png)
  *Hình minh họa, ảnh chụp từ clip nguồn (xem `sources`): cùng phép tính "nhân trọng số, cộng bias, qua Sigmoid" nhưng viết dạng ma trận. Dạng ma trận chưa phải phần tôi tự giải thích.*

- Trọng số: số dương càng lớn thì ảnh hưởng càng mạnh, cùng chiều. Số gần 0 thì không liên quan. Số âm thì ngược chiều, càng âm càng ngược.
- Bias: một số được cộng vào tổng để dịch ranh giới giữa âm và dương. Với ví dụ vận đơn, bias -8 làm trường hợp thiếu điều kiện ra số âm, trường hợp đủ điều kiện ra số dương.
- Sigmoid: số rất âm ra gần 0, số rất dương ra gần 1, số 0 ra 0,5. Không bao giờ ra đúng 0 hoặc 1.
- Cách tìm câu trả lời: xem những nơ-ron nào đang sáng lên, rồi cứ thế đi qua các layer cho tới layer cuối.

## Ví dụ của tôi
Quyết định hôm nay có đi ra ngoài không, với 3 yếu tố: trời nắng, không còn việc quan trọng ở nhà, xe còn xăng.
- Hết việc và còn xăng là điều kiện bắt buộc. Trời nắng không bắt buộc vì mưa thì mặc áo mưa.
- Trọng số: nắng = 0, hết việc = 3, còn xăng = 3.
- Nếu bỏ bias và lấy mốc so với 0 thì cả 3 ngày đều "đi", trong khi ngày A (hết xăng) không thể đi. Cộng bias -3 thì chỉ ngày B đi.
- Nếu mọi trọng số bằng nhau thì hai ngày khác nhau có thể ra cùng một tổng điểm, nên mất khả năng phân biệt.

Ví dụ vận đơn: 3 điều kiện bắt buộc, mỗi điều kiện trọng số 3. Đủ cả 3 thì tổng là 9, thiếu 1 thì tổng là 6. Chọn bias -8 thì đủ ra 1 (dương), thiếu 1 ra -2 (âm). Mốc nằm giữa 6 và 9.

## Giới hạn / khi nào sai
- Với hàng nghìn nơ-ron và trọng số thì không thể tự đặt tay từng số theo một tình huống cụ thể như trong ví dụ.
- Dấu của trọng số phải khớp với việc yếu tố đó ủng hộ hay cản quyết định. Trọng số âm cho một yếu tố đã thỏa sẽ kéo kết quả xuống, làm sai lựa chọn.

## Tôi đã gặp nó ở đâu
Project logistics xử lý vận đơn: một vận đơn sẵn sàng để delivery khi đủ các điều kiện như thời gian xe được assign không bị overlap với chuyến khác, khách hàng đã cọc tiền, hàng đã sẵn sàng ở kho. Nếu áp dụng mô hình nơ-ron, tôi sẽ đặt trọng số theo mức phù hợp của từng yếu tố và chọn bias để các điều kiện bắt buộc không bị bỏ sót.

## Liên kết
- Cách mạng tìm ra các trọng số và bias: chưa có ghi chú.

## Bổ sung từ agent
Kiến thức ngoài lời của tôi, kèm nguồn. Agent mới đọc phần tóm tắt tìm kiếm, chưa đọc kỹ từng trang, nên cần đọc nguồn gốc trước khi dùng cho blog.
- **Phạm vi của "nơ-ron nằm trong 0 → 1":** clip nguồn chỉ dùng Sigmoid (theo lời tôi kể lại). Với Sigmoid kết quả nằm trong (0, 1), nhưng hàm kích hoạt khác thì khác: ReLU không bị chặn ở phía trên, tanh nằm trong (-1, 1). Nguồn: [Activation functions, Imperial College](https://www.doc.ic.ac.uk/~bkainz/teaching/DL/notes/activations.pdf), [Intro to activation functions, DataCamp](https://www.datacamp.com/tutorial/introduction-to-activation-functions-in-neural-networks).
- **Phạm vi của "nối với tất cả nơ-ron layer trước":** đây là đặc điểm của fully connected layer, kiểu mạng clip mô tả. Ở convolutional layer, mỗi nơ-ron chỉ nối với một vùng nhỏ của layer trước. Nguồn: [Baeldung](https://www.baeldung.com/cs/neural-networks-conv-fc-layers), [Lecture notes: Neural network architectures, arXiv](https://arxiv.org/pdf/2304.05133).
- **Ví dụ vận đơn:** là phép so sánh của tôi. Hệ thống thật có thể chỉ dùng điều kiện đúng/sai, chưa kiểm chứng.
- **Khi viết blog:** nói rõ "trong mạng dùng Sigmoid" và "trong fully connected layer", đừng viết chung chung.
