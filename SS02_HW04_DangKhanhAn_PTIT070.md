# BÀI 4: Phân tích & Lựa chọn

## Liêm chính học thuật và Kiểm chứng đầu ra

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án B thể hiện đúng trách nhiệm của người học trong thời đại AI. AI chỉ là công cụ hỗ trợ sinh mã nguồn, còn người học phải có trách nhiệm kiểm chứng tính đúng đắn của kết quả trước khi sử dụng hoặc nộp bài. Trong lĩnh vực tài chính, việc sử dụng kiểu dữ liệu `double` có thể gây sai số làm tròn do cơ chế biểu diễn số thực trong hệ nhị phân. Những sai số nhỏ này có thể tích lũy qua nhiều lần tính lãi và dẫn đến kết quả không chính xác.

Vì vậy, người học cần chủ động tra cứu tài liệu Java chính thức để xác định giải pháp phù hợp là sử dụng lớp `BigDecimal` kết hợp với `RoundingMode`. Bên cạnh đó, việc xây dựng các trường hợp kiểm thử với số tiền lớn, lãi suất nhỏ hoặc thời gian gửi dài giúp xác minh rằng chương trình hoạt động chính xác trong các tình huống thực tế. Đây chính là vai trò "kiểm duyệt viên" (Verifier) được nhấn mạnh trong bài học.

## Nhược điểm của các phương án còn lại

### Phương án A

Phương án A thể hiện sự phụ thuộc hoàn toàn vào kết quả do AI tạo ra mà không thực hiện bước kiểm chứng. Việc hệ thống chấm tự động cho kết quả đúng với một số bộ dữ liệu đơn giản không có nghĩa là chương trình đúng trong mọi trường hợp. Đây là hành vi thiếu trách nhiệm học thuật và không đáp ứng yêu cầu đánh giá chất lượng phần mềm trong môi trường thực tế.

### Phương án C

Phương án C không giải quyết được vấn đề cốt lõi. Kiểu dữ liệu `float` vẫn là số thực dấu phẩy động và còn có độ chính xác thấp hơn `double`. Việc thay đổi từ `double` sang `float` không loại bỏ sai số tài chính mà thậm chí có thể làm sai số lớn hơn. Ngoài ra, việc bỏ qua bước nghiên cứu tài liệu và kiểm thử là không phù hợp với quy trình phát triển phần mềm chuyên nghiệp.
