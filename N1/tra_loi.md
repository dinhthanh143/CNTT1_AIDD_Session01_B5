# Trả lời bài tập N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào phải chọn `No, keep planning`?

Cần chọn **No, keep planning** ngay tại **Bước 1** (*"Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi"*), đồng thời yêu cầu agent chỉnh lại cả **Bước 2** và **Bước 3** trước khi chuyển sang viết mã.

---

## 2. Vì sao phải chọn `No, keep planning`?

Nếu đồng ý cho agent thực hiện kế hoạch hiện tại, mã nguồn sẽ mắc các lỗi sau:

1. **Làm hỏng danh sách gốc (vi phạm yêu cầu giữ nguyên cho màn hình lịch sử):**
   - Trong JavaScript, `Array.prototype.sort()` sắp xếp **trực tiếp trên mảng ban đầu (in-place)**.
   - Nếu gọi `sort` trực tiếp trên `list` (danh sách đang có), thứ tự gốc `T1` đến `T8` sẽ bị thay đổi, làm sai dữ liệu ở màn hình lịch sử.
   - Cần phải sao chép sang mảng mới (ví dụ `[...list].sort(...)`) trước khi sắp xếp.

2. **So sánh `due` bằng chuỗi trực tiếp sẽ sai hoặc lỗi với `due: null`:**
   - Khi `due` có giá trị `null`, việc gọi phương thức chuỗi (như `localeCompare`) sẽ gây lỗi `TypeError`, còn so sánh chuỗi thông thường có thể ép kiểu hoặc sắp xếp sai vị trí.
   - Do đó không thể chỉ so sánh `due` bằng chuỗi mà phải kiểm tra trường hợp `null` trước.

3. **Tách rời Bước 1 và Bước 2 thiếu rõ ràng:**
   - Việc tách riêng sắp xếp theo `due` rồi mới đưa việc đã xong xuống cuối mà không mô tả cách kết hợp tiêu chí trong một bộ so sánh (comparator) dễ dẫn đến việc làm mất thứ tự hạn trong nhóm đã xong hoặc làm xáo trộn thứ tự ban đầu.

4. **Lệnh kiểm tra ở Bước 3 chưa khớp với dự án bài tập:**
   - Đề bài kiểm tra bằng `node kiem_tra.js` trong thư mục `N1`, không phải `npm test`.

---

## 3. Những trường hợp nào kế hoạch chưa nói tới?

| Trường hợp | Yêu cầu thực tế của chị Linh | Thiếu sót trong kế hoạch |
|---|---|---|
| **Việc chưa có hạn (`due: null`)** | Phải đứng **sau** mọi việc có hạn (`YYYY-MM-DD`), ở cả nhóm chưa xong lẫn nhóm đã xong. | Chỉ nói so sánh `due` bằng chuỗi, không xử lý `null`. |
| **Các việc có cùng hạn (`a.due === b.due`)** | Giữ nguyên thứ tự cũ (ví dụ `T4` trước `T6`, hoặc hai việc cùng `due: null`). | Chưa nêu yêu cầu giữ ổn định thứ tự (trả về `0` khi bằng nhau). |
| **Thứ tự bên trong nhóm đã xong (`done: true`)** | Các việc đã xong xuống cuối và **bên trong nhóm đã xong cũng sắp theo hạn** (sớm trước, `null` cuối). | Bước 2 chỉ nói *"Đưa các việc đã xong xuống cuối"*, không nói đến thứ tự bên trong nhóm này. |
| **Bảo toàn danh sách gốc** | Trả về mảng mới; danh sách gốc (`list`) giữ nguyên thứ tự và nội dung từng phần tử. | Bước 1 gọi `sort` thẳng trên danh sách đang có. |
| **Danh sách rỗng (`[]`)** | Trả về mảng mới rỗng `[]` không lỗi. | Chưa đề cập trường hợp biên. |

---

## 4. Kết quả triển khai và tự kiểm

Hàm `sortByDue(list)` đã được cài đặt trong `./starter/script.js` (và nộp kèm bản `script.js`):
- Sao chép mảng bằng `[...list]` để không làm thay đổi mảng đầu vào.
- Ưu tiên `done === false` trước `done === true`.
- Trong cùng nhóm `done`: nếu `a.due === b.due` trả về `0` (giữ thứ tự cũ); nếu một trong hai là `null` thì đẩy về sau; còn lại so sánh chuỗi định dạng `YYYY-MM-DD`.

Kết quả chạy `node kiem_tra.js` đạt **11/11** mục:

```text
Bài N1 - Sắp xếp việc theo hạn - kiểm starter\script.js
  Đạt      Mã nền còn nguyên (danh sách việc, todayLocal, overdue)
  Đạt      Tệp chạy được và xuất hàm sortByDue
  Đạt      Cả danh sách T1-T8: mong đợi T1,T2,T4,T6,T7,T8,T3,T5
  Đạt      Danh sách gốc giữ nguyên thứ tự và từng việc
  Đạt      Trả về mảng mới, không phải chính danh sách gốc
  Đạt      Mỗi việc trong kết quả giữ nguyên nội dung
  Đạt      Cùng hạn giữ thứ tự cũ: [T6, T4, T2]: mong đợi T2,T6,T4
  Đạt      Việc chưa có hạn xếp sau việc có hạn: [T8, T1, T9 chưa có hạn]: mong đợi T1,T8,T9
  Đạt      Nhóm đã xong cũng theo hạn: [T5, T3, T1]: mong đợi T1,T3,T5
  Đạt      Việc đã xong chưa có hạn: [T9 đã xong, T5, T2]: mong đợi T2,T5,T9
  Đạt      Danh sách rỗng: mong đợi (rỗng)
Kết quả: 11/11 mục đạt
```
