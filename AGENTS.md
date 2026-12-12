# Hiến chương dự án: ngôn ngữ Vëžari

## Mục tiêu và tỷ lệ cảm hứng
Vëžari là một ngôn ngữ giả tưởng độc lập, được xây dựng để đọc thành tiếng tự nhiên, có ngữ pháp biến tố và sắc thái cổ ngữ. Tỷ lệ là định hướng thiết kế, không phải tỷ lệ từ vay mượn:

- **35% Nga:** biến tố đánh dấu vai trò ngữ pháp, ngôi và thể; cụm phụ âm tạo sức nặng và chiều sâu ngữ cảnh. Giới hạn cụm để dễ phát âm.
- **25% Việt:** nguyên âm sáng, ghép từ giàu hình ảnh và biểu đạt tình thái tinh tế; không giữ lối ghép các đơn tiết bất biến làm mô hình mặc định.
- **20% Latin:** gốc ngắn gọn, sắc thái nghi lễ; tiền tố/hậu tố minh bạch và trật tự từ linh hoạt để nhấn ý.
- **20% High Valyrian:** nhịp nối âm giàu nhạc tính, nhóm từ có quy tắc và âm hưởng cổ giả tưởng.

Các tỷ lệ áp dụng cho **đặc điểm hệ thống và cảm giác thẩm mỹ**. Không được sao chép từ vựng, hình thái từ hay cụm từ nguyên vẹn của ngôn ngữ tham chiếu.

## Luật từ vựng chống trùng/vay
1. Không dùng nguyên dạng từ có sẵn trong tiếng Nga, tiếng Việt, Latin hoặc High Valyrian làm từ Vëžari. Mỗi gốc từ phải được chế tác mới bằng cách đổi âm, ghép các mảnh âm tự đặt, hoặc cả hai; không dùng từ tham chiếu làm tiền thân trực tiếp.
2. Mỗi mục từ điển phải ghi rõ dạng mới, IPA, từ loại, nghĩa, nét cảm hứng về **đặc điểm** và thao tác biến âm/ghép âm. Mọi dạng có dấu `*` trong ghi chú chỉ là khuôn âm nội bộ giả định, không phải từ nguyên hay từ mượn.
3. Trước khi thêm gốc, đối chiếu toàn bộ từ điển dự án và kiểm tra xem chính tả/phát âm có trùng hoặc gần đến mức gây nhận nhầm với từ của bốn ngôn ngữ bị cấm hay không. Nếu nghi ngờ, đổi gốc trước khi chấp nhận; ghi nhận kết quả kiểm tra trong mục từ. Không tuyên bố đã kiểm tra nguồn ngoài nếu chưa thực hiện.
4. Phụ tố là hình vị ngữ pháp do dự án quy định, không phải cớ để chèn một từ vay mượn vào gốc. Không tự tạo từ chức năng ngoài từ điển mà không giải thích trong `grammar/rules.md`.

## Quy tắc sửa và mở rộng tài liệu
- Nội dung chính thức của dự án là Markdown thuần; không thêm chương trình, mã nguồn, hoặc quy trình yêu cầu chạy terminal.
- Giữ vai trò các tệp: luật/chỉ dẫn ở đây; âm vị và chế tác từ tại `phonology/sounds.md`; ngữ pháp tại `grammar/rules.md`; mục từ tại `lexicon/dictionary.md`; câu và văn bản mẫu tại `samples/texts.md`.
- Khi sửa quy tắc âm/ngữ pháp, cập nhật tài liệu quy tắc và rà lại mọi mục từ/câu mẫu bị ảnh hưởng trong cùng lượt sửa. Khi thêm hoặc đổi gốc từ, cập nhật từ điển và các câu mẫu dùng từ đó; không âm thầm đổi nghĩa hay chính tả đã công bố.
- Bảo toàn tỷ lệ 35/25/20/20 và nguyên tắc không vay từ. Mọi đề xuất mâu thuẫn phải được giải quyết bằng cách giữ nguyên hiến chương hoặc sửa hiến chương một cách minh bạch, không âm thầm làm lệch chuẩn.
- Dùng chính tả, IPA, cách ghi hình vị và quy ước trình bày hiện có; kiểm tra tính nhất quán giữa tất cả tài liệu trước khi hoàn tất.
- Giữ thay đổi tập trung, không xóa nội dung không liên quan và không thêm tệp ngoài cấu trúc được yêu cầu nếu chưa có lý do rõ ràng.
