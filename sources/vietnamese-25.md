# Chất liệu thiết kế Việt — 25%

## Phạm vi
Tài liệu này quy định phần cảm hứng cấu trúc chiếm **25%** trong hệ thống Vëžari; đây không phải tỷ lệ từ vay. Không ghi từ, âm tiết có nghĩa hay câu tiếng Việt làm dữ liệu từ vựng. Các dạng có dấu `*` chỉ là khuôn âm nội bộ trừu tượng, không phải từ hoặc từ nguyên.

## Đặc tính được chuyển hóa
- Ưu tiên nguyên âm sáng, rõ và nhịp đọc giàu hình ảnh.
- Ghép các gốc Vëžari đã được công bố để tạo hình ảnh có thể giải nghĩa từ thành tố.
- Tình thái có sắc độ tinh tế; thể hiện bằng tiểu từ hoặc cấu trúc đã được định nghĩa, không sao chép từ chức năng tiếng Việt.
- Chuyển chất liệu này vào một hệ biến tố; không lấy từ đơn tiết bất biến làm mô hình mặc định và không dùng thanh điệu từ vựng.

## Mảnh âm và khuôn nội bộ
Các mẫu dưới đây không mang nghĩa, không phải từ và không được đưa nguyên xi vào từ điển:

| Khuôn | Công dụng trong thiết kế |
|---|---|
| `*V₁-V₂` | Gợi chuỗi nguyên âm sáng; giữ hai nhịp nếu không có quy tắc nguyên âm đôi |
| `*CV-lV`, `*CV-nV` | Khuôn nhịp mở, dễ nối khi đọc |
| `*gốc-A + ë + gốc-B` | Khuôn ghép hình ảnh; A và B phải là gốc đã có trong từ điển |
| `*mệnh đề + sắc-thái` | Nhắc vị trí biểu đạt tình thái; hình vị thực tế phải tra trong ngữ pháp/từ điển |

`C` là phụ âm và `V` là nguyên âm theo `phonology/sounds.md`; chỉ số phân biệt âm tiết, không biểu thị thanh.

## Quy tắc trích xuất
1. Chọn độ sáng nguyên âm, nhịp mở, cách ghép hình ảnh hoặc sắc thái tình thái; không chọn từ nguồn.
2. Tạo âm tiết mới trong khuôn Vëžari; không giữ nguyên một chuỗi âm được nhận ra là từ/cụm từ của ngôn ngữ tham chiếu.
3. Ghép từ bằng gốc đã có và quy tắc tại `grammar/rules.md`; không tạo gốc hoặc tiểu từ ngầm.
4. Chỉ đưa gốc mới, có IPA và ghi chú rà soát, vào `lexicon/dictionary.md`.
