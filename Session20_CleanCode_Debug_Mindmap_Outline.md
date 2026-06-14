# 🧠 SƠ ĐỒ TƯ DUY TỔNG HỢP: SESSION 20 - CLEAN CODE & DEBUG - LÝ THUYẾT

Tài liệu này hệ thống hóa toàn bộ kiến thức lý thuyết của Session 20 một cách khoa học, chi tiết và trực quan để làm cơ sở xây dựng Bản đồ tư duy (Mindmap).

---

## 📌 1. LESSON 01 - CLEAN CODE (TỔNG QUAN)

### 🔹 Định nghĩa Clean Code
* Code sạch là mã nguồn dễ đọc, dễ hiểu đối với tất cả thành viên trong đội ngũ phát triển.
* Dễ dàng bảo trì (Maintainable), sửa đổi và mở rộng (Extensible) theo thời gian.
* Tác giả Michael Feathers từng nói: *"Code sạch luôn trông giống như được viết bởi một người viết có sự quan tâm tâm huyết."*

### 🔹 Tại sao phải viết Clean Code?
* **Giảm chi phí bảo trì (Maintenance Costs):** Trong vòng đời phần mềm, thời gian đọc hiểu và bảo trì code chiếm tới 80% thời gian làm việc của lập trình viên.
* **Hạn chế Nợ kỹ thuật (Technical Debt):** Code "ẩu" giúp chạy nhanh lúc đầu nhưng tạo ra gánh nặng sửa lỗi cực lớn về sau.
* **Tăng hiệu suất làm việc nhóm:** Giúp lập trình viên mới tiếp cận dự án nhanh chóng, giảm thiểu tối đa sự hiểu lầm về mặt logic.

### 🔹 Tiêu chí đánh giá Code sạch
* **Độ đọc hiểu (Readability):** Cấu trúc logic tường minh, mạch lạc từ trên xuống dưới.
* **Sự đơn giản (Simplicity):** Thực hiện giải quyết bài toán theo cách trực diện nhất. Không cố gắng thể hiện kỹ thuật phức tạp không cần thiết (KISS Principle - *Keep It Simple, Stupid*).
* **Tập trung (Focused):** Mỗi hàm, mỗi class chỉ nên giải quyết một vấn đề cốt lõi.

---

## 📌 2. LESSON 02 - MỘT SỐ NGUYÊN TẮC CLEAN CODE PYTHON

### 🔹 Quy ước đặt tên (Naming Conventions - Tuân thủ PEP 8)
* **Biến & Hàm (Variables & Functions):** Sử dụng `snake_case` (chữ thường, phân cách bằng dấu gạch dưới).
  * *Ví dụ tốt:* `user_id`, `calculate_total_price()`, `is_logged_in`
  * *Ví dụ xấu:* `userId`, `tinhtong()`, `data`
* **Hằng số (Constants):** Sử dụng `UPPER_CASE` (chữ in hoa toàn bộ, phân cách bằng dấu gạch dưới).
  * *Ví dụ:* `MAX_RETRY = 5`, `API_URL = "https://api.example.com"`
* **Lớp (Classes):** Sử dụng `PascalCase` / `CamelCase` (viết hoa chữ cái đầu tiên của mỗi từ).
  * *Ví dụ:* `OrderService`, `DatabaseConnection`, `UserProfile`
* **Tính gợi nhớ (Meaningful Names):** Tên phải thể hiện rõ ý định, ngữ cảnh. Tránh đặt tên biến một ký tự (`a`, `b`, `c`) trừ biến chạy trong vòng lặp (`i`, `j`).

### 🔹 Viết hàm chuẩn Clean Code (Functions)
* **Nguyên tắc đơn nhiệm (Single Responsibility Principle - SRP):** Một hàm chỉ nên làm duy nhất một việc. Nếu hàm của bạn vừa đọc dữ liệu từ file, vừa tính toán, vừa ghi vào DB -> hãy tách nhỏ nó ra.
* **Độ dài giới hạn:** Hàm nên ngắn gọn, lý tưởng nhất là có thể nhìn trọn vẹn trong một màn hình (thường dưới 20-30 dòng).
* **Tham số truyền vào (Arguments):** Càng ít càng tốt. Số lượng tham số đẹp nhất là nhỏ hơn hoặc bằng 3. Nếu cần truyền quá nhiều thông tin, hãy gom chúng thành một Đối tượng (Object) hoặc Dictionary.

### 🔹 Định dạng mã nguồn (Formatting & Style)
* **Thụt lề (Indentation):** Sử dụng chuẩn 4 khoảng trắng (spaces) cho mỗi cấp độ thụt lề, không dùng phím Tab (hoặc cấu hình IDE tự động chuyển Tab thành 4 Spaces).
* **Độ dài dòng tối đa:** Giới hạn trong khoảng 79 ký tự để tránh việc phải cuộn màn hình sang ngang khi đọc code.
* **Khoảng trắng:** Dùng khoảng trắng quanh các toán tử (`=`, `+`, `-`, `==`) để code thông thoáng hơn.
* **Công cụ tự động (Formatters):** Nên cấu hình các công cụ tự động dọn dẹp code như `Black`, `YAPF` hoặc `Flake8` vào IDE.

### 🔹 Nguyên tắc sử dụng Bình luận (Comments)
* Code sạch tự thân nó phải là một tài liệu giải thích tốt nhất (Self-documenting code).
* **Chỉ bình luận TẠI SAO (WHY):** Giải thích lý do chọn giải pháp này (nếu nó đặc biệt), không bình luận CÁI GÌ (WHAT) - tức là không giải thích từng dòng code đang làm gì một cách hiển nhiên.
* **Sử dụng Docstring:** Dùng cặp dấu ba nháy kép để viết chuỗi giải thích ở đầu mỗi Class hoặc Function nhằm định nghĩa chức năng, các tham số đầu vào (`Args`) và dữ liệu trả về (`Returns`).

---

## 📌 3. LESSON 03 - HANDLE EXCEPTION (XỬ LÝ NGOẠI LỆ)

### 🔹 Khái niệm & Mục đích
* Ngoại lệ (Exception) là các lỗi xảy ra trong quá trình chương trình đang chạy (Runtime Error) làm gián đoạn luồng xử lý bình thường.
* Việc bắt ngoại lệ giúp ứng dụng không bị crash (tắt đột ngột) trước mặt người dùng cuối, đồng thời giúp hệ thống xử lý lỗi một cách êm đẹp (Graceful Degradation).

### 🔹 Cấu trúc khối lệnh `try - except - else - finally`
* `try:` Đóng gói đoạn code có khả năng xảy ra lỗi cao (Đọc file, gọi API, chia cho 0, ép kiểu dữ liệu...).
* `except SpecificError:` Nơi xử lý khi có lỗi cụ thể xảy ra.
* `else:` Khối lệnh này chỉ chạy khi và chỉ khi khối `try` thực thi thành công hoàn toàn và không có bất kỳ ngoại lệ nào bị ném ra.
* `finally:` Khối lệnh bắt buộc phải chạy dù khối `try` có lỗi hay không lỗi. Thường dùng cho các tác vụ giải phóng tài nguyên hệ thống (Đóng kết nối database, đóng file đang mở).

### 🔹 Best Practices khi Handle Exception
* **Tuyệt đối không bắt lỗi chung chung:** Hạn chế dùng `except:` hoặc `except Exception:` trống rỗng mà không xử lý gì, vì nó sẽ nuốt mất lỗi hệ thống, khiến việc tìm lỗi (debug) trở nên vô vọng.
* **Catch những gì bạn có thể xử lý:** Chỉ viết code bắt ngoại lệ khi bạn đã có phương án giải quyết lỗi đó (Ví dụ: thử lại, ghi log lỗi, hoặc trả về giá trị mặc định).

---

## 📌 4. LESSON 04 - DEBUG CƠ BẢN VỚI PRINT & IDE

### 🔹 Phương pháp sử dụng `print()` (Trực quan thô sơ)
* **Cách thực hiện:** Chèn các hàm `print(variable)` vào giữa các luồng xử lý để in giá trị của biến ra terminal kiểm tra.
* **Ưu điểm:** Nhanh, đơn giản, không cần cấu hình, phù hợp với các đoạn code ngắn gọn.
* **Nhược điểm:**
  * Làm bẩn mã nguồn, sau khi sửa xong lỗi phải mất công tìm và xóa thủ công các dòng print này.
  * Không thể dừng chương trình tại thời gian thực để thay đổi giá trị biến kiểm tra thử nghiệm.
  * Kém hiệu quả đối với các hệ thống chạy bất đồng bộ (Asynchronous) hoặc hệ thống lớn.

### 🔹 Phương pháp Debug nâng cao với IDE (VS Code, PyCharm...)
* **Breakpoint (Điểm dừng):** Click chuột vào lề trái dòng code để đặt điểm dừng. Khi chạy chế độ Debug, chương trình sẽ chạy đến đúng dòng đó và tạm dừng lại để bạn quan sát toàn bộ trạng thái bộ nhớ.
* **Step Over (F8 / F10):** Chạy qua dòng lệnh hiện tại, chuyển đến dòng tiếp theo ở cùng cấp độ mà không đi vào chi tiết bên trong các hàm con.
* **Step Into (F7 / F11):** Đi sâu vào bên trong mã nguồn của hàm đang được gọi ở dòng hiện tại để xem chi tiết luồng xử lý bên trong hàm đó.
* **Step Out (Shift + F8):** Thoát nhanh ra khỏi hàm hiện tại để quay lại luồng gọi hàm ban đầu.
* **Variables Watch (Cửa sổ theo dõi biến):** Cho phép nạp các biến cần quan tâm vào danh sách để theo dõi sự thay đổi giá trị của chúng qua từng bước chạy trong Runtime.

---

## 📌 5. LESSON 05 - LOGGING

### 🔹 Tại sao Logging tối ưu hơn Print?
* Logging cho phép phân loại thông tin theo mức độ nghiêm trọng bằng các nhãn chuẩn hóa.
* Dễ dàng cấu hình đầu ra: Ghi trực tiếp ra Terminal, xuất ra File text (`app.log`), hoặc gửi qua Internet đến hệ thống quản lý tập trung.
* Có thể bật/tắt hiển thị log của từng module linh hoạt thông qua cấu hình hệ thống mà không cần phải can thiệp, xóa hay sửa đổi bất kỳ dòng code nào.

### 🔹 Các cấp độ Log tiêu chuẩn (Log Levels)
1. **`DEBUG` (Cấp độ thấp nhất):** Ghi lại thông tin chi tiết nhất, phục vụ trực tiếp cho lập trình viên tìm lỗi trong quá trình phát triển phần mềm.
2. **`INFO`:** Ghi nhận các sự kiện bình thường, khẳng định hệ thống đang chạy đúng lộ trình (Ví dụ: *"Khởi chạy Server thành công tại port 8000"*, *"User đăng nhập thành công"*).
3. **`WARNING`:** Cảnh báo về các sự cố tiềm ẩn có thể gây lỗi trong tương lai nhưng hiện tại hệ thống vẫn hoạt động bình thường (Ví dụ: *"Dung lượng ổ cứng còn dưới 10%"*, *"Sử dụng thư viện đã cũ sắp bị khai tử"*).
4. **`ERROR`:** Thông báo lỗi nghiêm trọng, một tính năng cụ thể nào đó đã thất bại không thực hiện được, nhưng tổng thể ứng dụng vẫn duy trì chạy tiếp được (Ví dụ: *"Không thể gửi email kích hoạt cho user"*).
5. **`CRITICAL` (Cấp độ cao nhất):** Lỗi cực kỳ thảm khốc, có nguy cơ làm sập hoàn toàn ứng dụng hoặc ngưng trệ toàn bộ hệ thống (Ví dụ: *"Mất kết nối với Database chính"*, *"Hết dung lượng bộ nhớ RAM"*).

### 🔹 Cấu hình Module `logging` cơ bản trong Python
* Sử dụng hàm `logging.basicConfig(level, format, filename, filemode)` để thiết lập cấu hình chung.
* **Format chuẩn thường dùng:** Bao gồm Thời gian (`asctime`), Cấp độ log (`levelname`), và Nội dung thông điệp lỗi (`message`).

---

## 📌 6. LESSON 06 - UNIT TEST

### 🔹 Khái niệm Unit Test là gì?
* Unit Test (Kiểm thử đơn vị) là việc viết mã nguồn để tự động kiểm tra các khối chức năng nhỏ nhất của phần mềm (thường là các hàm độc lập hoặc các phương thức trong Class).
* Unit Test bắt buộc phải chạy một cách cô lập, độc lập hoàn toàn với cơ sở dữ liệu hoặc các dịch vụ bên ngoài (Sử dụng kỹ thuật Mocking để giả lập dữ liệu ngoại vi nếu cần).

### 🔹 Lợi ích vượt trội của Unit Test
* **Đảm bảo chất lượng:** Khẳng định hàm chạy đúng 100% các test case (trường hợp biên, dữ liệu đúng, dữ liệu sai) trước khi bàn giao.
* **Tự tin Tái cấu trúc (Refactoring):** Khi cần tối ưu hóa code hoặc sửa đổi logic bên trong hàm, chỉ cần chạy lại bộ Unit Test. Nếu tất cả đều báo Xanh (Pass), chứng tỏ việc sửa đổi không làm hỏng các tính năng cũ hiện tại.
* **Tài liệu hóa mã nguồn:** Các file test chính là ví dụ thực tế và sống động nhất mô tả cách sử dụng hàm cho các lập trình viên khác tham khảo.

### 🔹 Thư viện viết Unit Test trong Python
* **`unittest`:** Thư viện tiêu chuẩn tích hợp sẵn trong Python, viết test theo mô hình Hướng đối tượng (OOP).
* **`pytest`:** Thư viện bên thứ ba rất phổ biến, cú pháp ngắn gọn, viết test theo dạng Functional (Hàm), hỗ trợ nhiều plugin mạnh mẽ.

### 🔹 Các phương thức Assert (Khẳng định) phổ biến trong `unittest`
* `assertEqual(actual, expected)`: Kiểm tra xem kết quả thực tế có bằng kết quả kỳ vọng không.
* `assertNotEqual(a, b)`: Kiểm tra xem hai giá trị có khác nhau không.
* `assertTrue(condition)` / `assertFalse(condition)`: Kiểm tra tính đúng/sai của một biểu thức logic.
* `assertIsNone(x)`: Kiểm tra xem biến có phải là `None` hay không.
* `assertRaises(ExceptionType)`: Kiểm tra xem hàm có ném ra đúng loại ngoại lệ mong muốn khi ta truyền vào dữ liệu sai hay không.

---
*Chúc bạn xây dựng bản đồ tư duy thành công và đạt kết quả cao trong kỳ đánh giá!*
