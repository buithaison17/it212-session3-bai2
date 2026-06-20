# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1) Prompt sau khi tối ưu

Bạn hãy đóng vai **một Giảng viên Java giàu kinh nghiệm, có phong cách giảng dạy trực quan, dễ hiểu cho sinh viên thực tập**.

Tôi đang học về **Java Garbage Collection (GC)** và cần bạn **tóm tắt + hệ thống hóa kiến thức** từ đoạn tài liệu dưới đây để dễ ghi nhớ và ôn tập.

### Nhiệm vụ:
1. Đọc đoạn tài liệu tôi cung cấp về **Java Garbage Collection**.
2. **Tóm tắt nội dung thành một bảng so sánh** giữa **Young Generation** và **Old Generation** theo đúng 4 tiêu chí sau:
   - **Các vùng con bên trong**
   - **Loại đối tượng lưu trữ**
   - **Điều kiện kích hoạt GC**
   - **Tốc độ thực thi của GC**
3. Sau bảng so sánh, hãy tạo thêm **một sơ đồ ASCII đơn giản** để mô tả **đường đi của một đối tượng** từ lúc được tạo bằng `new` cho đến khi được **promote lên Old Generation**.
4. Phần giải thích phải **ngắn gọn, dễ hiểu, có tính học tập**, ưu tiên cách diễn đạt giúp sinh viên dễ nhớ.
5. **Chỉ sử dụng thông tin có trong đoạn tài liệu được cung cấp**, không tự thêm kiến thức ngoài phạm vi văn bản.

### Yêu cầu định dạng đầu ra:
- Trả lời bằng **tiếng Việt**
- Trình bày theo thứ tự:
  1. **Bảng so sánh Young Generation vs Old Generation**
  2. **Sơ đồ ASCII mô tả vòng đời của object**
  3. **Kết luận ngắn 3–5 dòng để ghi nhớ nhanh**
- Toàn bộ kết quả đặt trong **khối code Markdown**

### Tài liệu đầu vào:
Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).

---

## 2) Phản hồi từ AI sau khi chạy thử prompt tối ưu

```md
# Tóm tắt Java Garbage Collection (GC)

## 1. Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|---|---|---|
| **Các vùng con bên trong** | Gồm **Eden Space** và **2 vùng Survivor (S0, S1)** | Không nêu vùng con cụ thể trong đoạn tài liệu |
| **Loại đối tượng lưu trữ** | Chủ yếu lưu **đối tượng mới được tạo ra** bằng từ khóa `new` | Lưu **đối tượng có thời gian sống dài**, đã sống sót qua nhiều lần Minor GC |
| **Điều kiện kích hoạt GC** | Khi **Eden Space đầy** sẽ kích hoạt **Minor GC** | Khi **Old Generation đầy** sẽ kích hoạt **Major GC / Full GC** |
| **Tốc độ thực thi của GC** | **Nhanh hơn** vì chỉ xử lý vùng nhớ trẻ | **Chậm hơn nhiều** vì phải duyệt phạm vi lớn hơn, có thể quét toàn bộ Heap và gây **Stop-the-world** |

---

## 2. Sơ đồ ASCII mô tả đường đi của object trong GC

```text
new Object()
    |
    v
+------------------+
|   Eden Space     |
| (Young Gen)      |
+------------------+
    |
    | Eden đầy
    | => Minor GC
    v
+------------------+
| Survivor S0/S1   |
| (Young Gen)      |
+------------------+
    |
    | Sống sót qua nhiều lần
    | Minor GC, đủ "tuổi"
    v
+------------------+
| Old Generation   |
+------------------+
    |
    | Old Gen đầy
    | => Major GC / Full GC
    v
Dọn dẹp bộ nhớ