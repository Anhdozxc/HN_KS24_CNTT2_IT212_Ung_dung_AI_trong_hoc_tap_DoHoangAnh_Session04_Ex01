# BÀI TẬP 1: PHÂN TÍCH VÀ LỰA CHỌN PROMPT TỐI ƯU HÓA MÃ NGUỒN

## 1. Đáp án lựa chọn

**Chọn phương án B.**

> “Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class `DiscountService` trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.”

## 2. Phân tích vì sao phương án B tối ưu nhất

Phương án B là prompt tối ưu nhất vì có đầy đủ 5 thành phần của một prompt hiệu quả: **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng đầu ra**. Các thành phần này giúp AI hiểu chính xác công việc cần làm, giảm nguy cơ tạo mã sai nghiệp vụ hoặc trả lời không đúng yêu cầu.

### 2.1. Vai trò

Prompt yêu cầu AI **đóng vai Java Senior Developer**. Vai trò này định hướng AI áp dụng tư duy của một lập trình viên có kinh nghiệm: ưu tiên khả năng đọc, bảo trì, bảo toàn hành vi hiện tại và tuân thủ tinh thần Clean Code. Nhờ đó, đầu ra không chỉ ngắn hơn mà còn hợp lý trong bối cảnh một dự án Java thực tế.

### 2.2. Mục tiêu

Mục tiêu được nêu trực tiếp và cụ thể: **tái cấu trúc logic rẽ nhánh lồng nhau thành guard clauses hoặc return sớm**. AI không phải tự suy đoán thế nào là “đẹp hơn”, mà biết chính xác kỹ thuật cần sử dụng. Điều này bám sát yêu cầu đề bài và giúp giải quyết nhược điểm chính của đoạn mã cũ là nhiều tầng `if-else` lồng nhau.

### 2.3. Ngữ cảnh

Prompt xác định rõ đối tượng cần xử lý là class `DiscountService` với logic tính chiết khấu hiện có. Cụm từ “logic rẽ nhánh lồng nhau phức tạp” cho AI biết vấn đề trọng tâm nằm ở cấu trúc điều kiện, không phải thay đổi công thức chiết khấu hay thiết kế lại toàn bộ hệ thống.

### 2.4. Ràng buộc

Phương án B có các ràng buộc quan trọng:

- **Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu:** tránh làm sai các mức chiết khấu theo loại khách hàng, số tiền hóa đơn và ngày lễ.
- **Không thay đổi kiểu dữ liệu đầu vào/đầu ra:** vẫn dùng `String type`, `double amount`, `boolean isHoliday` và trả về `double`, nhờ đó không ảnh hưởng đến các nơi đang gọi hàm trong dự án cũ.
- **Sử dụng Java 11:** giúp mã AI sinh ra phù hợp với phiên bản công nghệ được chỉ định, tránh dùng cú pháp hoặc thư viện không tương thích.

Các ràng buộc trên thể hiện nguyên tắc sử dụng AI có trách nhiệm: AI được hỗ trợ tái cấu trúc, nhưng con người vẫn kiểm soát yêu cầu kỹ thuật và tính đúng đắn nghiệp vụ.

### 2.5. Định dạng đầu ra

Prompt yêu cầu đầu ra gồm **khối mã nguồn Java hoàn chỉnh** và **giải thích ngắn bằng tiếng Việt**. Nhờ vậy, người dùng có thể dễ dàng sao chép để kiểm tra, chạy thử và so sánh với mã cũ; đồng thời hiểu được lý do AI tổ chức lại điều kiện theo dạng return sớm. Định dạng rõ ràng cũng tránh trường hợp AI chỉ mô tả lý thuyết mà không đưa ra mã nguồn có thể sử dụng.

## 3. Lý do loại trừ phương án A

> “Tái cấu trúc code Java trên để nó đẹp hơn.”

Phương án A quá ngắn và mơ hồ. Prompt này không xác định AI cần đóng vai trò gì, không chỉ rõ kỹ thuật guard clauses, không nêu yêu cầu giữ nguyên nghiệp vụ, không quy định phiên bản Java và cũng không yêu cầu định dạng đầu ra.

Nguy cơ của phương án A là AI có thể tự chọn nhiều hướng khác nhau như đổi tên biến, tách hàm, dùng `switch`, dùng `Map`, thay đổi công thức tính hoặc viết lại theo phong cách khác. Một số thay đổi có thể làm mã nhìn gọn hơn nhưng vô tình làm sai logic chiết khấu. Vì vậy, phương án A không đủ khả năng kiểm soát đầu ra của AI.

## 4. Lý do loại trừ phương án C

> “Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể.”

Phương án C có đề cập đến việc giảm `if-else` lồng nhau, nhưng lại ép AI sử dụng `Stream API`. Đây không phải công cụ phù hợp cho bài toán điều kiện rẽ nhánh đơn giản trong hàm `calculateDiscount`.

`Stream API` thường phù hợp khi xử lý tập dữ liệu như danh sách, mảng hoặc collection. Trong khi đó, hàm này chỉ nhận một loại khách hàng, một số tiền và một trạng thái ngày lễ. Cố gắng dùng Stream API chỉ để làm mã ngắn hơn có thể khiến mã khó đọc, khó debug và không đạt đúng mục tiêu dùng guard clauses của đề bài.

Ngoài ra, phương án C không yêu cầu giữ nguyên logic nghiệp vụ, không nêu phiên bản Java, không có vai trò chuyên môn cụ thể và không quy định định dạng đầu ra. Việc ưu tiên “ngắn gọn nhất” cũng có thể khiến AI đánh đổi tính rõ ràng, khả năng bảo trì và độ an toàn của logic tính chiết khấu.

## 5. Kết luận

Phương án B là lựa chọn phù hợp nhất vì cung cấp đầy đủ vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng đầu ra. Prompt này hướng AI refactor class `DiscountService` bằng guard clauses một cách có kiểm soát, đồng thời bảo toàn nghiệp vụ chiết khấu và khả năng tương thích của mã Java hiện có.
