# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

---

## Đáp án: Phương án C

---

## 1. Phân tích Phương án C — Phương án đúng tư duy Iterative Prompting

**Phương án C:** *Giữ nguyên phiên chat cũ, phản hồi trực tiếp cho AI bằng cách chỉ rõ điểm chưa tối ưu (vòng lặp chạy đến n-1 quá chậm đối với số lớn) và đưa ra chỉ dẫn bổ sung (yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp thuật toán từ O(n) xuống O(√n)).*

### Áp dụng đúng quy trình Iterative Prompting (3 bước):

| Bước | Quy trình | Phương án C thực hiện như thế nào |
|---|---|---|
| **Bước 1: Đánh giá (Evaluate)** | Xem xét phản hồi của AI từ lượt trước, xác định kết quả đã đạt yêu cầu hay chưa. | Người dùng nhận ra code AI trả về dùng thuật toán duyệt từ 2 đến n-1, tốc độ chậm — chưa đạt yêu cầu về hiệu năng. |
| **Bước 2: Nhận diện lỗi (Identify)** | Chỉ ra chính xác điểm nào trong phản hồi cần cải thiện, vấn đề cụ thể là gì. | Người dùng xác định rõ vấn đề: *"vòng lặp chạy đến n-1 quá chậm đối với số lớn"* — đây là điểm bottleneck cần sửa. |
| **Bước 3: Tinh chỉnh (Refine)** | Gửi prompt bổ sung với hướng dẫn cụ thể để AI điều chỉnh kết quả, giữ nguyên ngữ cảnh cuộc trò chuyện. | Người dùng đưa ra chỉ dẫn cụ thể: *"sửa vòng lặp chỉ chạy đến căn bậc hai của n, giảm độ phức tạp từ O(n) xuống O(√n)"* — prompt tinh chỉnh rõ ràng, có mục tiêu. |

### Tại sao Phương án C hiệu quả:

- **Giữ nguyên phiên chat cũ:** AI có bộ nhớ ngữ cảnh (context) từ các lượt trước. Khi tiếp tục trong cùng phiên chat, AI hiểu được code gốc đã sinh ra và yêu cầu ban đầu, từ đó chỉ cần sửa đúng phần được chỉ ra mà không cần viết lại từ đầu.
- **Phản hồi có chỉ dẫn cụ thể:** Thay vì nói chung chung "hãy tối ưu hơn", người dùng chỉ rõ *cái gì sai* (vòng lặp đến n-1) và *muốn sửa thành gì* (vòng lặp đến √n). AI nhận được đủ thông tin để sinh ra kết quả chính xác ngay lượt tiếp theo.
- **Đây chính là bản chất của Iterative Prompting:** Một vòng lặp liên tục *Prompt → Đánh giá → Tinh chỉnh → Prompt mới* cho đến khi đạt kết quả mong muốn.

---

## 2. Phân tích Phương án A — Không hiệu quả

**Phương án A:** *Bỏ cuộc và tự viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.*

| Vấn đề | Giải thích |
|---|---|
| **Bỏ qua hoàn toàn quy trình Iterative Prompting** | Không thực hiện bất kỳ bước nào trong 3 bước (Đánh giá → Nhận diện → Tinh chỉnh). Người dùng dừng lại ngay sau lượt đầu tiên mà không cho AI cơ hội cải thiện. |
| **Đánh giá sai năng lực của AI** | AI không "ngu" — nó chỉ trả lời dựa trên prompt nhận được. Nếu prompt không yêu cầu tối ưu hiệu năng cụ thể, AI sẽ trả về giải pháp đơn giản nhất (brute force). Lỗi nằm ở prompt, không phải ở AI. |
| **Lãng phí thời gian** | Tự viết lại bằng tay mất nhiều công sức hơn so với việc gửi thêm 1 prompt tinh chỉnh. Iterative Prompting giúp tiết kiệm thời gian bằng cách tận dụng AI như một cộng sự lặp đi lặp lại. |

---

## 3. Phân tích Phương án B — Không hiệu quả

**Phương án B:** *Mở phiên chat mới từ đầu và dán lại prompt ban đầu nhưng đổi từ viết hoa, hy vọng AI sẽ tự hiểu.*

| Vấn đề | Giải thích |
|---|---|
| **Mất ngữ cảnh (context)** | Mở phiên chat mới đồng nghĩa với việc xóa toàn bộ lịch sử trò chuyện. AI không biết lượt trước đã trả về gì, không biết vấn đề cần sửa là gì. Phải bắt đầu lại từ số 0. |
| **Không tinh chỉnh prompt** | Dán lại prompt cũ chỉ đổi viết hoa — về bản chất nội dung prompt không thay đổi. AI sẽ hiểu yêu cầu giống hệt lần trước và rất có thể trả về kết quả tương tự (vẫn duyệt từ 2 đến n-1). |
| **Dựa vào may mắn thay vì phương pháp** | "Hy vọng AI tự hiểu" không phải là chiến lược. Iterative Prompting yêu cầu người dùng **chủ động nhận diện vấn đề và đưa ra chỉ dẫn cụ thể**, không phải thử lại ngẫu nhiên và mong kết quả khác. |
| **Vi phạm nguyên tắc Iterative** | Iterative Prompting nhấn mạnh việc **xây dựng trên kết quả trước** (build upon previous output). Mở chat mới là hành động "reset" — ngược lại hoàn toàn với tư duy lặp và tối ưu dần. |

---

## Bảng so sánh tổng hợp

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|---|---|---|---|
| Đánh giá kết quả AI | Không (bỏ cuộc) | Không (bỏ qua) | **Có** (nhận ra vòng lặp chậm) |
| Nhận diện điểm cần sửa | Không | Không | **Có** (duyệt đến n-1) |
| Tinh chỉnh prompt | Không | Không (chỉ đổi viết hoa) | **Có** (yêu cầu dùng √n) |
| Giữ ngữ cảnh chat | Không áp dụng | Không (mở chat mới) | **Có** (tiếp tục chat cũ) |
| Đúng quy trình Iterative | Không | Không | **Có** |
