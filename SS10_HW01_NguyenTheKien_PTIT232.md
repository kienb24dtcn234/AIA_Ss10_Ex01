# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án: **Phương án B**

## Lý do chọn Phương án B

- **Workspace-level Context:** Antigravity (version 1.23+) có khả năng index toàn bộ thư mục dự án `Guai-api`, hiểu được mối liên kết giữa Controller → Service → Repository → JWT Security Filter trong cùng một phiên phân tích. AI nhìn thấy toàn bộ luồng xử lý `/api/v1/checkout` xuyên suốt từ endpoint đến database mà không cần copy-paste thủ công.
- **Prompt chuyên nghiệp:** Gán vai trò System Analyst + yêu cầu output theo chuẩn SRS (Pre-conditions, Main flow, Exceptions) — AI sinh tài liệu đúng format nghiệp vụ ngay lần đầu, không cần chỉnh sửa nhiều.
- **Không bị Context Loss:** Vì AI đọc tất cả file cùng lúc thông qua Indexing, nó hiểu được luồng gọi xuyên file: request đi qua JWT Filter xác thực → Controller nhận request → Service xử lý logic thanh toán → Repository truy vấn DB. Không mất thông tin ở bất kỳ bước nào.
- **Đúng công cụ đã học Session 10:** Antigravity là Agentic Assistant có khả năng phân tích dự án đa file — đây là thế mạnh cốt lõi được nhấn mạnh trong bài học về phân tích và xây dựng SRS.

## Lý do loại trừ Phương án A

- **Thất thoát ngữ cảnh nghiêm trọng (Context Loss):** Copilot Chat trong VSCode chỉ hiểu file đang mở hoặc đoạn code được bôi đen. Khi giải thích từng file riêng lẻ, AI không thấy mối quan hệ giữa Controller gọi Service, Service gọi Repository, hay JWT Filter chặn request trước khi đến Controller.
- **Tốn thời gian tổng hợp thủ công:** Sinh viên phải tự ghép nối các đoạn giải thích rời rạc từ 5+ file thành một tài liệu SRS mạch lạc — dễ bỏ sót exception flow hoặc sai thứ tự luồng xử lý.
- **Không tận dụng sức mạnh Agentic:** Copilot Chat là Inline Code Assistant tiêu chuẩn, phù hợp sinh code/sửa lỗi nhanh tại chỗ — không phải công cụ tối ưu cho phân tích nghiệp vụ đa file.

## Lý do loại trừ Phương án C

- **Giới hạn Context Window:** Copy 5 file Java dán vào ChatGPT/Gemini Web dễ vượt giới hạn ngữ cảnh (Context Window Limit). Khi vượt giới hạn, AI "quên" nội dung các file đầu tiên → phân tích thiếu sót, bỏ mất logic ở file đầu.
- **Context Switching liên tục:** Phải Alt+Tab qua lại giữa IDE và trình duyệt, copy-paste thủ công 5 file → tốn thời gian, dễ copy thiếu hoặc nhầm file.
- **Mất liên kết giữa các file:** ChatGPT Web không có khả năng đọc cấu trúc project (package, import, dependency injection). Nó chỉ thấy 5 đoạn text rời rạc, không hiểu file nào gọi file nào → SRS sinh ra có thể sai luồng nghiệp vụ.
- **Rủi ro bảo mật:** Dán code dự án nội bộ (đặc biệt JWT Security Filter chứa logic xác thực) lên AI công cộng miễn phí có nguy cơ bị dùng làm dữ liệu huấn luyện.
