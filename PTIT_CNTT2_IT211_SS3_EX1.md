

### 1. Đáp án lựa chọn
**Đáp án: Phương án B**

### 2. Phân tích chi tiết lý do Phương án B tối ưu nhất
Phương án B là cấu trúc prompt hoàn hảo nhất vì nó kết hợp đầy đủ **5 thành phần cốt lõi**, giúp thiết lập một "bản đặc tả yêu cầu" chặt chẽ, định hướng AI sinh mã nguồn chính xác 100% ngay từ lần đầu tiên:

* **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."* -> Kích hoạt vùng tri thức chuyên sâu của AI về lập trình Java, các quy chuẩn thiết kế mã nguồn sạch (Clean Code, OOP).
* **Goal (Mục tiêu):** *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."* -> Xác định rõ ràng bài toán cần giải quyết, tên lớp và tên hàm mong muốn.
* **Context (Bối cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."* -> Giúp AI sử dụng đúng cú pháp hiện đại của Java 17 và các thư viện tương thích hoàn toàn với Spring Boot 3.x (`jakarta.persistence`).
* **Constraint (Ràng buộc):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."* -> Thiết lập các quy tắc nghiệp vụ (Business Rules) không thể thay đổi, ép AI tuân thủ đúng kiến trúc bảo mật.
* **Format (Định dạng đầu ra):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."* -> Đảm bảo AI hiển thị code trong khối Markdown dễ copy và có chú thích trực quan.

### 3. Nhược điểm của các phương án còn lại
* **Phương án A:** Thiếu hoàn toàn **Role**, **Context**, và **Format**. AI dễ sinh ra mã nguồn cũ kỹ (Java 8). Vì không có ràng buộc cụ thể, AI sẽ tự chế ra các tên hàm không đồng bộ với dự án, khiến lập trình viên mất thời gian sửa tay.
* **Phương án C:** Thiếu **Role**, **Context** bị chung chung (không có version), **Constraint** và **Format** lỏng lẻo. AI có thể tự "ảo tưởng" thuật toán mã hóa thô (như MD5/SHA256) thay vì dùng `PasswordEncoder` chuẩn của Spring Security, đầu ra sẽ thiếu chú thích tiếng Việt.

---

