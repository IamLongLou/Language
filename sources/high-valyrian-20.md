# Chất liệu thiết kế High Valyrian — 20%

## Phạm vi
Tài liệu này quy định phần cảm hứng cấu trúc chiếm **20%** trong hệ thống Vëžari; đây không phải tỷ lệ từ vay. Không ghi từ, hình thái hay câu High Valyrian làm dữ liệu từ vựng. Dạng có dấu `*` chỉ là khuôn âm nội bộ trừu tượng, không phải từ hoặc từ nguyên.

## Đặc tính được chuyển hóa
- Nhạc tính khi nối âm, nhịp âm tiết cân đối và nguyên âm chuyển tiếp rõ.
- Phân lớp từ có quy tắc để người đọc nhận biết chức năng; các lớp Vëžari được định nghĩa trong ngữ pháp.
- Âm hưởng cổ giả tưởng hình thành từ nhịp, trọng âm và phối hợp âm vị riêng, không từ việc sao chép từ vựng hoặc đuôi từ nguồn.
- Khi đọc liền, ranh giới hình vị vẫn được bảo toàn.

## Mảnh âm và khuôn nội bộ
Đây là mô tả cấu trúc thuần túy, không mang nghĩa và không phải mục từ:

| Khuôn | Công dụng trong thiết kế |
|---|---|
| `*CV.CV` | Gợi nhịp hai âm tiết cân đối |
| `*V₁.V₂` | Gợi chuyển tiếp nguyên âm; giữ hiatus nếu quy tắc Vëžari yêu cầu |
| `*gốc + dấu-lớp` | Nhắc việc phân lớp có hệ thống; dấu thực tế phải định nghĩa trong ngữ pháp |
| `*gốc₁ + ë + gốc₂` | Khuôn nối hình vị, không xóa ranh giới khi phát âm |

`C` và `V` là âm vị Vëžari; dấu chấm biểu thị ranh giới âm tiết. Không dùng khuôn để tái tạo dạng từ High Valyrian.

## Quy tắc trích xuất
1. Chọn một đặc tính nhịp/âm vị hoặc nguyên tắc phân lớp; không trích từ/cụm từ nguồn.
2. Tạo chuỗi âm mới theo `phonology/sounds.md`, giữ nhịp tự nhiên và trọng âm ổn định.
3. Chỉ định nghĩa lớp từ hay hình vị trong `grammar/rules.md`; không để nguồn này trở thành kho từ chức năng.
4. Chỉ gốc đã qua rà soát mới được công bố trong `lexicon/dictionary.md`.
