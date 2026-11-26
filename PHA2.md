


# BÀI LÀM PHA 2 

- **Họ tên:** MAI HUY HOÀNG 
- **Lớp:** HN-KS26-CNTT1
- **Link repository Pha2:** [https://github.com/maihuyhoang19012008-jpg/B-I-L-M-PHA-1-HACKTHON-02/tree/main]
- **Công cụ AI đã dùng (Gemini):**



## 4.2. Trích xuất tin nhắn  ra JSON

**KET QUA AI**

```text
[Dưới đây là thông tin đặt lịch của khách hàng đã được tổng hợp và phân loại rõ ràng:

### 1. Thông tin khách hàng

* **Họ và tên:** Trịnh Quốc Huy
* **Số điện thoại:** 0948 556 677
* **Số CCCD:** 024091008899
* **Email:** huy.trinh@example.com

### 2. Chi tiết dịch vụ & Lịch hẹn

* **Dịch vụ:** Cạo vôi răng (Mã: **CAOVOI**)
* **Số lượng khách:** 3 người (2 người lớn, 1 trẻ em 10 tuổi)
* **Ngày khám:** 23/12/2026
* **Khung giờ yêu cầu:** Buổi chiều
* **Tình trạng thanh toán:** Đã chuyển khoản đặt cọc **200.000 VNĐ**

---

Bạn có muốn tôi thực hiện thêm thao tác nào với dữ liệu này không (ví dụ: **tạo sự kiện trên Google Calendar**, **lưu vào Danh bạ**, **ghi chú**, hay **soạn tin nhắn/email xác nhận** gửi cho khách)?]

**Link trò chuyện:** [https://gemini.google.com/app/c0f45f6ea873c2b5?is_sa=1&is_sa=1&android-min-version=301356232&ios-min-version=322.0&campaign_id=bkws&utm_source=sem&utm_medium=paid-media&utm_campaign=bkws&pt=9008&mt=8&ct=p-growth-sem-bkws&gclsrc=aw.ds&gad_source=1&gad_campaignid=22165684207&gbraid=0AAAAApk5BhlCRdg5rEBUH0fgxwO39vagK&gclid=CjwKCAiAq5rYBhB-EiwAhj1RduX4HBxPYwYt2V6wwk9l_VHY8g1o-EkLBGkn7wA6En1huH5dDNq9fBoCD2EQAvD_BwE&pli=1]

> Đáp án tham khảo để đối chiếu (không dán vào khối KET QUA AI):

```json
[```json
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "1 người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "1 người dị ứng thuốc tê"
  }
]

```
]
```

## 4.3. Báo giá vé bằng Chain-of-Thought

**KET QUA AI**

```text
[```python
caovoi_adult = 350000
num_adults = 6

# Bước 1: tiền người lớn
tien_nguoi_lon = num_adults * caovoi_adult

# Bước 2: tiền trẻ em
# 2 trẻ em (7 tuổi và 11 tuổi) -> từ 6 đến 12 tuổi -> 80% giá người lớn
# 1 bé 4 tuổi -> dưới 6 tuổi -> miễn phí (0 đồng)
child_7_11_price = int(caovoi_adult * 0.8)
num_children_7_11 = 2
tien_tre_em = num_children_7_11 * child_7_11_price

# Bước 3: tiền dịch vụ
tien_dich_vu = tien_nguoi_lon + tien_tre_em

# Bước 4: giảm giá nhóm
# Nhóm từ 5 người lớn trở lên (6 >= 5) -> giảm 10% trên tiền dịch vụ
giam_gia = int(tien_dich_vu * 0.1)
tien_dich_vu_sau_giam = tien_dich_vu - giam_gia

# Bước 5: phí X-quang
# 3 người cần chụp X-quang (mỗi người 1 phim) -> 3 phim * 150.000
xray_price = 150000
num_xray = 3
phi_xray = num_xray * xray_price

# Bước 6: tổng tiền
tong_tien = tien_dich_vu_sau_giam + phi_xray

print(f"Bước 1 (Tiền người lớn): {tien_nguoi_lon:,}")
print(f"Giá trẻ em 6-12 tuổi: {child_7_11_price:,}")
print(f"Bước 2 (Tiền trẻ em): {tien_tre_em:,}")
print(f"Bước 3 (Tiền dịch vụ): {tien_dich_vu:,}")
print(f"Bước 4 (Giảm giá 10%): {giam_gia:,} -> Sau giảm: {tien_dich_vu_sau_giam:,}")
print(f"Bước 5 (Phí X-quang): {phi_xray:,}")
print(f"Bước 6 (Tổng tiền): {tong_tien:,}")


```

```text
Bước 1 (Tiền người lớn): 2,100,000
Giá trẻ em 6-12 tuổi: 280,000
Bước 2 (Tiền trẻ em): 560,000
Bước 3 (Tiền dịch vụ): 2,660,000
Bước 4 (Giảm giá 10%): 266,000 -> Sau giảm: 2,394,000
Bước 5 (Phí X-quang): 450,000
Bước 6 (Tổng tiền): 2,844,000


```

Dưới đây là bảng báo giá chi tiết theo từng bước cho nhóm khách hàng làm dịch vụ **CAOVOI** (Khám và cạo vôi răng):

### Bước 1: Tiền người lớn

* **Trường hợp áp dụng:** 6 người lớn làm dịch vụ CAOVOI, giá gốc `350.000` đồng/người lớn.
* **Tính toán:** $6 \times 350.000 = 2.100.000$ đồng.

### Bước 2: Tiền trẻ em

* **Trường hợp áp dụng:**
* **2 trẻ em (7 tuổi và 11 tuổi):** Thuộc nhóm từ 6 đến 12 tuổi, tính `80%` giá người lớn: $350.000 \times 80\% = 280.000$ đồng/trẻ.
* **1 bé 4 tuổi:** Dưới 6 tuổi, được miễn phí (`0` đồng).


* **Tính toán:** $2 \times 280.000 + 0 = 560.000$ đồng.

### Bước 3: Tiền dịch vụ

* **Trường hợp áp dụng:** Tổng tiền người lớn và tiền trẻ em trước khi giảm giá.
* **Tính toán:** $2.100.000 + 560.000 = 2.660.000$ đồng.

### Bước 4: Giảm giá nhóm

* **Trường hợp áp dụng:** Nhóm có `6` người lớn (từ 5 người lớn trở lên) nên được giảm `10%` trên tiền dịch vụ.
* **Tính toán:**
* Số tiền được giảm: $2.660.000 \times 10\% = 266.000$ đồng.
* Tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000$ đồng.



### Bước 5: Phí X-quang

* **Trường hợp áp dụng:** 3 người cần chụp X-quang (mỗi người 1 phim = 3 phim), giá `150.000` đồng/phim, không áp dụng giảm giá nhóm.
* **Tính toán:** $3 \times 150.000 = 450.000$ đồng.

### Bước 6: Hoàn tất thanh toán xuất hóa đơn nếu khách hàng yêu cầu

* **Tổng tiền thanh toán:** Tiền dịch vụ sau giảm + Phí chụp X-quang:

$$2.394.000 + 450.000 = 2.844.000\text{ đồng}$$


* Xác nhận thông tin xuất hóa đơn theo yêu cầu của khách hàng (nếu có) và thu đủ tổng số tiền `2.844.000` đồng.

[RESULT: 2.844.000 đồng]]
```

**Link trò chuyện:** [https://gemini.google.com/app/1cfb72174b1f6189?is_sa=1&is_sa=1&android-min-version=301356232&ios-min-version=322.0&campaign_id=bkws&utm_source=sem&utm_medium=paid-media&utm_campaign=bkws&pt=9008&mt=8&ct=p-growth-sem-bkws&gclsrc=aw.ds&gad_source=1&gad_campaignid=22165684207&gbraid=0AAAAApk5Bhl7UqooYkF6xlz_u5qJA5Dtp&gclid=CjwKCAiAzp_YBhAJEiwASf8kHaLV6Te-ZNguBpp5580znKQMd2H7jPYVHRLiQ3eP3a9ftwnr90v0mBoCpLkQAvD_BwE]

### b) Kiểm tra kết quả AI

- **Kết luận:** [Điền "Đúng" hoặc "Sai" so với phép tính đối chiếu bên dưới]
- Nếu AI **đúng**: xác nhận lại hệ thống 
- Nếu AI **sai**: ghi bước sai đầu tiên: [Bước ...]; kết quả đúng của bước đó: [ ... ].

> Đáp án tham khảo để đối chiếu (tự bấm lại máy tính kiểm tra từng bước):
`
```python
b1 = 6 * 350000
b2 = 2 * (350000 * 0.8) + 0
b3 = b1 + b2
b4_discount = b3 * 0.1
b4_after = b3 - b4_discount
b5 = 3 * 150000
b6 = b4_after + b5
print(b1, b2, b3, b4_discount, b4_after, b5, b6)


```

```text
2100000 560000.0 2660000.0 266000.0 2394000.0 450000 2844000.0


```

Dưới đây là kết quả đối chiếu và kiểm tra lại toàn bộ các bước tính toán:

* **Bước 1 (Tiền người lớn):** $6 \times 350.000 = 2.100.000$ đồng (Khớp).
* **Bước 2 (Tiền trẻ em):** $2 \times (350.000 \times 80\%) + 0 = 2 \times 280.000 = 560.000$ đồng (Khớp).
* **Bước 3 (Tiền dịch vụ):** $2.100.000 + 560.000 = 2.660.000$ đồng (Khớp).
* **Bước 4 (Giảm giá nhóm 10%):**
* Tiền giảm: $2.660.000 \times 10\% = 266.000$ đồng.
* Tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000$ đồng (Khớp).


* **Bước 5 (Phí X-quang):** $3 \times 150.000 = 450.000$ đồng (Khớp).
* **Bước 6 (Tổng tiền thanh toán):** $2.394.000 + 450.000 = 2.844.000$ đồng (Khớp).

* **Kết luận:** Đúng
* **Xác nhận hệ thống:** Tất cả 6 bước tính toán và kết quả cuối cùng `[RESULT: 2.844.000 đồng]` hoàn toàn chính xác theo đúng quy tắc tính giá và số liệu đầu vào đã cho.
## 4.4. Dây chuyền xử lý khiếu nại  kết quả Trạm 1

**KET QUA AI**

```text
[Bài làm của bạn đã nắm đúng hướng của kỹ thuật **Prompt Chaining** và **Xử lý ngắt quãng (Continuation Prompting)**, tuy nhiên có một số lỗi cú pháp và logic quan trọng cần chỉnh sửa để hệ thống AI thực thi chính xác:

### 1. Sửa lại Prompt phân loại (Trạm 1)

Trong prompt gốc của bạn, cấu trúc JSON bị thiếu kiểu dữ liệu mẫu và sai dấu câu ở trường cuối cùng (`bac_si` thiếu dấu hai chấm). Bạn nên định nghĩa rõ kiểu dữ liệu (`boolean`: `true`/`false`) để tránh việc mô hình tự điền văn bản dài dòng.

```text
<email_khieu_nai>
Gia đình tôi 3 người đã đặt lịch cạo vôi răng. Cả 2 lần hẹn ngày 05/11/2026 và 12/11/2026 chúng tôi đều phải chờ hơn 1 tiếng so với giờ hẹn. Bác sĩ Nam khám rất kỹ, tôi không có gì phàn nàn về bác sĩ. Tôi đề nghị phòng khám giải quyết thỏa đáng.
</email_khieu_nai>

Phân loại khiếu nại trên và trả về CHÍNH XÁC một đối tượng JSON với 4 trường boolean (true/false) sau:
{
  "tre_hen": boolean,
  "thiet_bi": boolean,
  "bac_si": boolean,
  "khac": boolean
}

Không giải thích gì thêm, chỉ trả về đối tượng JSON.

```

---

### 2. Sửa lỗi cú pháp ở mục b (Kiểm tra đầu ra JSON)

Ở ý 1, chuỗi giá trị hợp lệ của bạn đang bị thiếu dấu ngoặc kép và thừa/thiếu dấu phẩy. Cần chuẩn hóa lại thành mảng (array) đúng chuẩn:

1. Đảm bảo trường `loai_su_co` thuộc một trong 4 giá trị hợp lệ trong mảng: `["thiet_bi", "bac_si", "tre_hen", "khac"]`.
2. Kiểm tra kiểu dữ liệu và ràng buộc: `so_khach` phải là số nguyên (`integer`), và độ dài của chuỗi `tom_tat` không vượt quá 20 từ.

---

### 3. Tối ưu hóa mục c (Câu lệnh viết tiếp - Continuation Prompt)

Prompt của bạn đang gặp 2 vấn đề:

* **Mâu thuẫn ngữ cảnh:** Vừa yêu cầu AI viết tiếp một đoạn văn bị ngắt giữa chừng, vừa yêu cầu viết lại toàn bộ email từ đầu ở đoạn dưới.
* **Lệch tên thẻ XML:** Thẻ mở viết có dấu cách `<ket_qua_tram 2 >` trong khi thẻ đóng viết liền `<ket_qua_tram_2>`. Trong XML/Prompting, thẻ mở và đóng phải khớp nhau tuyệt đối.

Dưới đây là bản hoàn chỉnh gộp đúng logic để AI chỉ viết tiếp phần còn thiếu dựa trên dữ liệu Trạm 2:

```text
Bạn là nhân viên chăm sóc khách hàng của Nha khoa Nụ Cười. 
Dựa trên dữ liệu trong thẻ <ket_qua_tram_2>, hãy viết tiếp phần nội dung còn thiếu cho email phản hồi khách hàng đang bị ngắt giữa chừng dưới đây.

Yêu cầu:
- Bắt đầu viết tiếp NGAY TẠI vị trí bị ngắt, TUYỆT ĐỐI KHÔNG lặp lại đoạn văn bản đã có.
- Nêu lời xin lỗi chân thành, thông báo chính xác mức đền bù có trong JSON (không tự ý thay đổi).
- Giọng điệu chuyên nghiệp, tổng độ dài toàn bộ email dưới 150 từ.

<ket_qua_tram_2>
(Dán dữ liệu JSON của Trạm 2 vào đây)
</ket_qua_tram_2>

Đoạn văn bản bị ngắt giữa chừng:
"....NHA KHOA Nụ Cười xin hoàn lại Quý khách khoản "

```

*(Lưu ý: Bạn nên sửa lỗi chính tả viết hoa lộn xộn ở đoạn văn mồi thành `"NHA KHOA Nụ Cười xin hoàn lại Quý khách khoản "` để phần nối tiếp của AI giữ được văn phong chuyên nghiệp).*]

**Link trò chuyện:** [https://gemini.google.com/app/9e60c7860e0355fc?is_sa=1&is_sa=1&android-min-version=301356232&ios-min-version=322.0&campaign_id=bkws&utm_source=sem&utm_medium=paid-media&utm_campaign=bkws&pt=9008&mt=8&ct=p-growth-sem-bkws&gclsrc=aw.ds&gad_source=1&gad_campaignid=22165684207&gbraid=0AAAAApk5Bhl7UqooYkF6xlz_u5qJA5Dtp&gclid=CjwKCAiAzp_YBhAJEiwASf8kHRX9dBJiuDCqbzAwSlAGd9byaCibxuIAv1sVhDEI_wse9rlp_eftVhoCPYUQAvD_BwE]

> Đáp án tham khảo để đối chiếu Trạm 1:


```

> Gợi ý kiểm tra chuỗi Trạm 2 (prompt có sẵn, không viết)

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
[| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| Đúng thông tin (50%) | 1,0/5,0 | Báo giá *"450k/răng"* (sai so với chuẩn 500.000 đồng/răng) và bảo hành *"bong sau 8 tháng... làm lại free"* (sai so với chuẩn: tháng 7–12 giảm 50%, không miễn phí). | Báo giá đúng 500.000 đồng/răng và nêu rõ bảo hành từ tháng thứ 7 đến tháng thứ 12 được giảm 50% chi phí làm lại. |
| Đầy đủ (30%) | 1,5/3,0 | Chỉ đề cập giá và bảo hành (đáp ứng 2 ý thông tin) nhưng **thiếu** lời mời khách cung cấp ngày hẹn và khung giờ để đặt lịch. | Bổ sung câu mời khách chọn ngày và khung giờ mong muốn để phòng khám hỗ trợ đặt lịch hẹn. |
| Giọng điệu (20%) | 1,0/2,0 | Dùng các từ ngữ suồng sã, thiếu tính chuyên nghiệp như *"free"*, *"nha"*, *"inbox"*. | Thay bằng ngôn ngữ chuẩn mực, chuyên nghiệp (ví dụ: *"miễn phí"*, *"ạ"*, *"nhắn tin cho bên em"*). |

**Tổng điểm: 3,5/10**]
```

**Link trò chuyện:** [https://gemini.google.com/app/31b16070d672214d?is_sa=1&is_sa=1&android-min-version=301356232&ios-min-version=322.0&campaign_id=bkws&utm_source=sem&utm_medium=paid-media&utm_campaign=bkws&pt=9008&mt=8&ct=p-growth-sem-bkws&gclsrc=aw.ds&gad_source=1&gad_campaignid=22165684207&gbraid=0AAAAApk5Bhl7UqooYkF6xlz_u5qJA5Dtp&gclid=CjwKCAiAzp_YBhAJEiwASf8kHf2WoH1UWG8Q34GRkCovVMPGNrXUEdCKgDYOGXFPnJ65e6wDCezIhBoC_6EQAvD_BwE]



