# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi             | Gọi tiếp                  | Giá trị trả về     |
| ------------------- | ------------------------- | ------------------ |
| reverse_code("ABC") | "A" + reverse_code("BC")  | "A" + "BC" = "ABC" |
| reverse_code("BC")  | "B" + reverse_code("C")   | "B" + "C" = "BC"   |
| reverse_code("C")   | "C" + reverse_code("")    | "C" + "" = "C"     |
| reverse_code("")    | kh gọi tiếp ,đây là cơ sở | ""                 |

Cách sửa phần ghép: đặt kí tự xuống cuối

    return reverse_code(code[1:]) + code[0]

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi  | Ghi chú                                                          |
| ------- | ------ | ---------------------------------------------------------------- |
| 1       | "7887" | dài 4, '7' == '7' -> gọi tiếp với "88"                           |
| 2       | "88"   | dài 2, '8' == '8' -> gọi tiếp với " "                            |
| 3       | ""     | dài 0, không bằng 1 nên không dừng -> chạy code[0] -> IndexError |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

    "121":'1'=='1'-> "2" -> dài 1 -> true

    mỗi lần gọi chuỗi ngắn đi 2 ký tự. chuỗi độ dài lẻ đi 3 -> 1.luôn dùng ở 1 ký tựn nên kh bao giờ chạm tới chuỗi rống vì vầy mã cũ "may mắn" chạy đúng với độ dài lẻ

    thử mã lẻ không đối xứng
    123": '1' != '3' -> False. Đúng. "12341": '1' == '1' -> "234": '2' != '4' -> False. Đúng.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

    if len(code) <= 1:
    return True

    Chuỗi độ dài lẻ rút dần về 1 ký tự, còn chuỗi độ dài chẵn rút dần về chuỗi rỗng. Điều kiện <= 1 bắt được cả hai trường hợp.

    Mã	    Diễn biến	                        Kết quả

    ""      dài 0 ≤ 1 → dừng                    True
    "11"    '1' == '1' → gọi "" → dừng      True
    "12"    '1' != '2' → dừng               False

## 5. Ba câu hỏi kiểm tra sau khi sửa

Câu hỏi reverse_code is_symmetric
(1) Cơ sở trả đúng chưa? Chuỗi rỗng đảo lại vẫn là "". Đúng. Chuỗi rỗng và chuỗi 1 ký tự luôn đối xứng, trả True. Đúng.
(2) Phần ghép đúng chưa? Coi như phần còn lại đã đảo đúng. Ký tự đầu phải nằm cuối, nên viết reverse_code(code[1:]) + code[0]. Đúng. Đầu khác cuối thì trả False. Đầu bằng cuối thì kết quả phụ thuộc phần giữa, nên trả is_symmetric(code[1:-1]). Đúng.
(3) Có tiến về cơ sở không? Mỗi lần ngắn đi 1 ký tự, nên chắc chắn về tới "". Mỗi lần ngắn đi 2 ký tự, về 1 hoặc 0, đều nằm trong <= 1.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

Hàm Mã dài k Mã dài 20 (tối đa) Mã dài 5.000
reverse_code k + 1 lời gọi 21 5.001 → RecursionError
is_symmetric (xấu nhất: mã đối xứng) k // 2 + 1 lời gọi 11 2.501 → RecursionError

Python mặc định chỉ cho khoảng 1.000 lời gọi lồng nhau. Mã giao dịch thật dài tối đa 20 ký tự nên vẫn an toàn. Mã 5.000 ký tự thì vượt giới hạn và chương trình báo lỗi. Với chuỗi dài như vậy nên dùng vòng lặp thay cho đệ quy.
