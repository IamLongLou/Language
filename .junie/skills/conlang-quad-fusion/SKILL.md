---
name: conlang-quad-fusion
description: Thiết kế, rà soát và mở rộng Vëžari theo tỷ lệ cảm hứng 35% Nga, 25% Việt, 20% Latin, 20% High Valyrian; chống vay/trùng từ và giữ nhất quán tài liệu.
---

# Skill: thiết kế Vëžari theo bốn nguồn cảm hứng

## Khi sử dụng
Dùng skill này khi tạo hoặc sửa âm vị, ngữ pháp, mục từ, câu mẫu hay tư liệu thiết kế Vëžari. Nếu chỉ trả lời câu hỏi chung không yêu cầu thay đổi dự án, không tự ý sửa tài liệu.

## Thứ tự tài liệu
Trước khi viết hoặc sửa, đọc `AGENTS.md`, bốn tài liệu `sources/`, rồi đọc tài liệu đích và các tài liệu phụ thuộc:

- Âm vị/chế tác gốc: `phonology/sounds.md`.
- Ngữ pháp: `grammar/rules.md`.
- Từ vựng chính thức duy nhất: `lexicon/dictionary.md`.
- Câu và văn bản mẫu: `samples/texts.md`.

Tài liệu trong `sources/` chỉ chứa đặc điểm cảm hứng, khuôn âm/mảnh âm đã trừu tượng hóa và cách trích xuất. Không đặt từ chính thức, nghĩa từ vựng, hay từ/cụm nguyên dạng của bốn ngôn ngữ tham chiếu vào đó. Các khuôn `*...` là ký hiệu nội bộ giả định, không phải từ nguyên.

## Chuẩn thiết kế không được lệch
- Giữ tỷ trọng cảm hứng **35% Nga – 25% Việt – 20% Latin – 20% High Valyrian** trên đặc điểm của toàn hệ thống; đây không phải tỷ lệ từ vựng hay từ vay.
- Nga: biến tố vai trò/ngôi/thể và cụm âm có kiểm soát. Việt: nguyên âm sáng, ghép giàu hình ảnh, tình thái tinh tế nhưng có biến tố. Latin: gốc cô đọng, hình vị rõ, trật tự linh hoạt có đánh dấu. High Valyrian: nhịp nối âm, phân lớp nhất quán, sắc thái cổ giả tưởng.
- Không sao chép từ vựng, hình thái hay cụm từ nguyên vẹn. Không tạo từ chức năng hoặc phụ tố ngoài định nghĩa ở `grammar/rules.md` và `lexicon/dictionary.md`.
- Chỉ dùng Markdown thuần; không thêm chương trình/mã nguồn hay yêu cầu chạy terminal.

## Quy trình tạo hoặc sửa
1. Đọc hiến chương và các tài liệu nguồn trước; xác định tỷ trọng/đặc điểm đang được dùng, không để một nguồn lấn át.
2. Đọc tài liệu đích và mọi tài liệu bị ảnh hưởng. Giữ nguyên dạng, nghĩa và quy ước đã công bố trừ khi yêu cầu sửa rõ ràng.
3. Khi tạo gốc, dựng khuôn âm nội bộ mới theo `phonology/sounds.md`; không lấy từ thật làm tiền thân trực tiếp. Ghi chính tả, IPA, từ loại, nghĩa, đặc tính cảm hứng, thao tác tạo dạng và trạng thái rà trùng trong từ điển.
4. Rà toàn bộ `lexicon/dictionary.md` để tìm trùng nội bộ và đọc đối chiếu nguy cơ gần âm/gần chữ với bốn ngôn ngữ tham chiếu. Nếu có nghi ngờ, đổi gốc trước khi công bố. Chỉ nói đã tra cứu nguồn ngoài nếu việc đó thực sự được thực hiện; nếu không, ghi rõ giới hạn rà soát.
5. Khi sửa quy tắc âm/ngữ pháp, rà lại mọi mục từ và câu mẫu chịu ảnh hưởng; khi đổi gốc/nghĩa, cập nhật các câu mẫu dùng mục đó.
6. Kiểm tra IPA, cấu trúc âm tiết, trọng âm, hình vị, cách viết, nghĩa dịch và tỷ trọng giữa các tệp. Chỉ sửa phần liên quan; không ghi đè toàn bộ tệp hay xóa nội dung không liên quan.

## Danh sách kiểm tra trước khi hoàn tất
- [ ] Bốn nguồn chỉ là kho đặc tính/khuôn âm, không phải từ điển chính thức.
- [ ] Mọi gốc mới là sáng tạo độc lập, có IPA và giải thích thao tác tạo.
- [ ] Đã rà nội bộ và ghi đúng phạm vi kiểm tra trùng; không khẳng định quá mức về nguồn ngoài.
- [ ] Tỷ lệ 35/25/20/20 được giữ nguyên và thể hiện qua đặc điểm hệ thống.
- [ ] Quy tắc và ví dụ nhất quán; các tài liệu phụ thuộc đã được rà.
- [ ] Thay đổi chỉ gồm Markdown cần thiết, không có mã nguồn hoặc quy trình terminal.
