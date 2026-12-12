# Chất liệu thiết kế Nga — 35%

## Phạm vi
Tài liệu này quy định phần cảm hứng cấu trúc chiếm **35%** trong hệ thống Vëžari; đây không phải tỷ lệ từ vay. Không ghi từ, hình thái hay câu tiếng Nga làm dữ liệu từ vựng. Các dạng có dấu `*` dưới đây chỉ là khuôn âm nội bộ trừu tượng, không phải từ hoặc từ nguyên.

## Đặc tính được chuyển hóa
- Biến tố đánh dấu vai trò danh từ bằng cách; động từ phân biệt ngôi, số và thể.
- Cụm phụ âm đầu/cuối tạo độ chắc và sắc thái, nhưng bị giới hạn để dễ phát âm.
- Trọng âm gốc ổn định giúp hình thái dài vẫn nhận ra được.
- Quan hệ ngữ pháp cho phép đảo trật tự từ có chủ đích; không sao chép bảng biến cách hay hình vị của ngôn ngữ nguồn.

## Mảnh âm và khuôn nội bộ
Đây là các mẫu cấu trúc, không mang nghĩa và không phải mục từ:

| Khuôn | Công dụng trong thiết kế |
|---|---|
| `*C+r`, `*C+l` | Gợi cụm đầu chắc; chỉ dùng khi âm tiết còn đọc thuận |
| `*s+C` | Gợi cụm đầu xát + tắc, không cho phép cụm quá dày |
| `*V+r`, `*V+s`, `*V+k` | Khuôn âm cuối vang hoặc tắc/xát có giới hạn |
| `*gốc + đuôi-cách` | Nhắc đến nguyên tắc biến tố; đuôi thực tế chỉ được định nghĩa ở `grammar/rules.md` |

`C` là phụ âm bất kỳ phù hợp bảng âm Vëžari; `V` là nguyên âm Vëžari. Không coi các khuôn trên là gốc để thêm thẳng vào từ điển.

## Quy tắc trích xuất
1. Chọn một đặc tính (cụm phụ âm, trọng âm hoặc biến tố), không chọn từ nguồn.
2. Tạo khuôn mới bằng âm vị Vëžari; thay đổi và phối hợp cấu trúc đủ để tránh mô phỏng một từ hay hình thái đã có.
3. Nếu cụm khó đọc hoặc vượt giới hạn, tách cụm bằng `ë` theo `phonology/sounds.md`.
4. Ghi phụ tố ngữ pháp ở `grammar/rules.md`; ghi một gốc đã qua rà soát ở `lexicon/dictionary.md` בלבד.
