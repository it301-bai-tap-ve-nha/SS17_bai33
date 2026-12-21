# Phân tích lỗi: bảng shop cần hỗ trợ

## 1. Chạy tay mã hiện tại

| Lượt i | scores[i] trước | scores[i] sau lần dịch đầu | Ô bị dịch | List sau lượt |
|---|---|---|---|---|
| 1 | 92 | Không dịch | Không có | [78, 92, 85, 64, 97] |
| 2 | 85 | 92 | scores[1] sang scores[2] | [78, 92, 92, 64, 97] |
| 3 | 64 | 92 | scores[2] sang scores[3] | [78, 92, 92, 92, 97] |
| 4 | 97 | Không dịch | Không có | [78, 92, 92, 92, 97] |

Ghi chú thêm:
- Ở lượt i = 1 và i = 4, điều kiện scores[j] > scores[i] sai ngay từ đầu nên không có lần dịch nào.
- Ở lượt i = 2, sau khi dịch 92 sang scores[2] (làm mất 85), j giảm còn 0 nên điều kiện j > 0 sai, vòng lặp dừng và ghi scores[1] = scores[2] (tức 92).
- Ở lượt i = 3, sau khi dịch 92 sang scores[3] (làm mất 64), j giảm còn 1 nên kiểm tra scores[1] > scores[3] (tức 92 > 92) cho kết quả sai, vòng lặp dừng và ghi scores[2] = scores[3] (tức 92).

## 2. Lỗi làm mất giá trị cần chèn

- Dòng làm mất giá trị cần chèn là scores[j + 1] = scores[j] trong vòng while, do mã hiện tại không lưu scores[i] ra biến tạm key trước khi dịch.
- Lỗi chỉ xảy ra khi có ít nhất một lần dịch vì ngay lần dịch đầu tiên j đang bằng i - 1 nên j + 1 chính là i. Phép gán ghi đè thẳng lên scores[i], làm cả các phép so sánh tiếp theo lẫn dòng gán scores[j + 1] = scores[i] đều đọc nhầm giá trị mới bị ghi đè. Nếu list đã xếp sẵn tăng dần thì vòng while không chạy lần nào nên giá trị không bị mất.

## 3. Lỗi không chèn được lên ô 0

- Dòng gây lỗi là điều kiện while j > 0 and scores[j] > scores[i]: vì viết j > 0 thay vì j >= 0. Khi j giảm về 0 thì vòng lặp dừng ngay mà không xét ô 0, nên vị trí chèn j + 1 luôn từ 1 trở lên.
- Chạy tay lượt chèn 55 (i = 4) vào [61, 70, 84, 90, 55] theo mã hiện tại:
  - Ban đầu j = 3: điều kiện j > 0 đúng và scores[3] (90) > scores[4] (55) đúng nên dịch 90 sang scores[4], list thành [61, 70, 84, 90, 90] (giá trị 55 bị mất), j giảm còn 2.
  - Ở j = 2: điều kiện j > 0 đúng, nhưng scores[2] (84) > scores[4] (90) sai nên vòng lặp dừng.
  - Gán scores[3] = scores[4] (tức 90), list cuối cùng là [61, 70, 84, 90, 90].
  - Lưu ý ngay cả khi đã lưu biến tạm key mà vẫn giữ j > 0 thì 55 vẫn bị kẹt ở ô 1 ([61, 55, 70, 84, 90]).

## 4. Lỗi ứng với bước nào

- Bước B3 (giữ lại phần tử đầu của phần chưa xếp làm giá trị đang chèn): thiếu lệnh key = scores[i] trước vòng while.
- Bước B4 (đi từ cuối phần đã xếp sang trái tới hết list, dịch phần tử lớn hơn sang phải): sai ở điều kiện while khi viết j > 0 (bỏ sót ô 0, đúng phải là j >= 0) và so sánh với scores[i] thay vì biến key (đúng phải là scores[j] > key).
- Bước B5 (đặt giá trị đang chèn vào ô trống): viết scores[j + 1] = scores[i] thay vì scores[j + 1] = key.

## 5. Chèn 55 sau khi sửa

- Ở lượt i = 4 với key = 55, vòng dịch lần lượt dịch đủ 4 phần tử: 90 (ô 3 sang ô 4), 84 (ô 2 sang ô 3), 70 (ô 1 sang ô 2) và 61 (ô 0 sang ô 1).
- Sau khi dịch 61, j giảm từ 0 xuống -1. Vòng dịch dừng vì lối ra đã đi hết list qua ô 0 (vế j >= 0 sai), rồi gán scores[-1 + 1] = scores[0] = 55 để được [55, 61, 70, 84, 90].

## 6. Đảo thứ tự hai vế của điều kiện

- Nếu viết scores[j] > key and j >= 0, Python xét vế trái trước nên khi chèn 55 và j giảm xuống -1, chương trình vẫn truy cập scores[-1] trước rồi mới xét j >= 0.
- Trong Python không xảy ra IndexError vì chỉ số âm -1 hợp lệ và trỏ về phần tử cuối đang chứa 90; phép so sánh 90 > 55 trả True, sau đó gặp -1 >= 0 trả False nên vòng lặp vẫn dừng và vô tình ra kết quả đúng. Tuy nhiên cách viết này sai nguyên tắc an toàn vì đọc nhầm phần tử ngoài vùng đang xét (và ở ngôn ngữ không có chỉ số âm như C hoặc Java sẽ gây lỗi ngoài biên). Giữ j >= 0 đứng trước tận dụng cơ chế đoản mạch để dừng ngay khi j = -1 mà không bao giờ đọc scores[-1].

## 7. Số phép so sánh khi thêm một shop

Giả sử bảng đã xếp có n shop (n >= 1) và thêm 1 shop mới vào cuối:
- Tính riêng lượt chèn shop mới (lượt i = n): ít nhất 1 phép so sánh (điểm shop mới lớn hơn hoặc bằng scores[n - 1]), nhiều nhất n phép so sánh (điểm shop mới nhỏ hơn tất cả n shop cũ nên so sánh từ ô n - 1 về tới ô 0).
- Tính toàn bộ lời gọi hàm insertion_sort trên list n + 1 phần tử (n - 1 lượt đầu đã có thứ tự, mỗi lượt tốn 1 phép so sánh): ít nhất n phép so sánh và nhiều nhất 2n - 1 phép so sánh (ví dụ n = 4 thì thêm 95 tốn 4 phép so sánh, thêm 55 tốn 7 phép so sánh).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: [] | [] (trả về None) | [] (trả về None) |
| Một phần tử: [50] | [50] (trả về None) | [50] (trả về None) |
| Điểm trùng: [80, 80, 75] | [75, 80, 80] (trả về None) | [75, 80, 80] (trả về None) |
| Phần tử nhỏ nhất ở cuối: [61, 70, 84, 90, 55] | [55, 61, 70, 84, 90] (trả về None) | [55, 61, 70, 84, 90] (trả về None) |