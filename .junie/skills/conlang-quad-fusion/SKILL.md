---
name: conlang-quad-fusion
description: Thiết kế, rà soát và mở rộng Vëžari theo tỷ lệ cảm hứng 35% Nga, 25% Việt, 20% Latin, 20% High Valyrian; chống vay/trùng từ và giữ nhất quán tài liệu.
---

# Skill: thiết kế Vëžari theo bốn nguồn cảm hứng

## Khi sử dụng
Dùng skill này khi tạo hoặc sửa âm vị, ngữ pháp, mục từ, câu mẫu hay tư liệu thiết kế Vëžari. Nếu chỉ trả lời câu hỏi chung không yêu cầu thay đổi dự án, không tự ý sửa tài liệu. Chỉ chỉnh các tệp nằm trong phạm vi người dùng cho phép; không mở rộng phạm vi chỉ để làm theo quy trình chung.

## Thứ tự đọc tài liệu
Trước khi viết hoặc sửa, đọc `AGENTS.md`, cả bốn tài liệu `sources/`, `phonology/sounds.md`, `grammar/rules.md`, `lexicon/dictionary.md`, `samples/texts.md`, rồi đọc skill này và tài liệu đích cùng các tài liệu phụ thuộc.

- `phonology/sounds.md`: âm vị, chính tả, cấu trúc âm tiết và chế tác gốc.
- `grammar/rules.md`: hình thái, cú pháp, chức năng của phụ tố và từ chức năng.
- `lexicon/dictionary.md`: từ vựng chính thức duy nhất.
- `samples/texts.md`: câu, văn bản và cách phân tích mẫu.

Tài liệu trong `sources/` chỉ chứa đặc điểm cảm hứng, khuôn âm/mảnh âm đã trừu tượng hóa và cách trích xuất. Không đặt từ chính thức, nghĩa từ vựng, hay từ/cụm nguyên dạng của bốn ngôn ngữ tham chiếu vào đó. Các khuôn `*...` là ký hiệu nội bộ giả định, không phải từ nguyên. Nguồn tham khảo phương pháp được dẫn trong skill hoặc báo cáo nghiên cứu; không biến chúng thành mục từ hay nguồn gốc từ.

## Nguyên tắc bất biến
- Giữ tỷ trọng cảm hứng **35% Nga – 25% Việt – 20% Latin – 20% High Valyrian** trên đặc điểm của toàn hệ thống; đây không phải tỷ lệ từ vựng hay từ vay.
- Nga: biến tố vai trò/ngôi/thể và cụm âm có kiểm soát. Việt: nguyên âm sáng, ghép giàu hình ảnh, tình thái tinh tế nhưng có biến tố. Latin: gốc cô đọng, hình vị rõ, trật tự linh hoạt có đánh dấu. High Valyrian: nhịp nối âm, phân lớp nhất quán, sắc thái cổ giả tưởng.
- Không sao chép từ vựng, hình thái hay cụm từ nguyên vẹn; không dùng từ thật làm tiền thân trực tiếp cho gốc mới. Không tạo từ chức năng hoặc phụ tố ngoài định nghĩa ở `grammar/rules.md` và `lexicon/dictionary.md`.
- Nội dung chính thức là Markdown thuần. Không tạo chương trình/mã nguồn, không cài công cụ, không chạy terminal và không yêu cầu người dùng làm các việc đó.
- Hiến chương và quy tắc Vëžari ưu tiên hơn mọi lời khuyên chung hoặc nguồn tham khảo bên ngoài. Nếu có xung đột, giữ chuẩn Vëžari và nêu rõ lý do.

## Quy trình tạo hoặc sửa
1. Đọc hiến chương và cả bốn tài liệu nguồn nội bộ trước; xác định đặc điểm đang dùng và giữ cân bằng bốn tỷ trọng.
2. Xác định đúng phạm vi, đọc tài liệu đích và các tệp chịu ảnh hưởng. Giữ nguyên dạng, nghĩa và quy ước đã công bố trừ khi yêu cầu sửa rõ ràng.
3. Với quy tắc âm vị/ngữ pháp, mô tả chức năng và điều kiện áp dụng trước khi đưa vào ví dụ. Với gốc mới, tạo khuôn âm nội bộ chưa mang nghĩa theo `phonology/sounds.md`, không lấy từ tham chiếu làm mẫu gốc.
4. Ghi mục từ mới trong từ điển với chính tả, IPA, từ loại, nghĩa, đặc tính cảm hứng, thao tác tạo dạng và kết quả rà trùng theo quy ước hiện có.
5. Chỉ sửa các tệp được phép và phần cần thiết. Khi thay đổi quy tắc âm/ngữ pháp, rà các mục từ và câu mẫu chịu ảnh hưởng; khi đổi gốc/nghĩa, rà các câu mẫu dùng mục đó. Nếu yêu cầu giới hạn phạm vi không cho phép cập nhật chéo, không sửa ngoài phạm vi mà phải nêu rõ phần phụ thuộc chưa cập nhật.
6. Giữ thay đổi tập trung; không ghi đè toàn bộ tệp, đổi nghĩa/chính tả âm thầm hoặc xóa nội dung không liên quan.

## Kiểm tra chống trùng và nguồn dẫn
- Trước khi chấp nhận gốc, rà toàn bộ `lexicon/dictionary.md` về trùng hoặc gần trùng chính tả, IPA, nghĩa và dạng gốc; sau đó kiểm tra nguy cơ nhận nhầm về chữ và âm với tiếng Nga, tiếng Việt, Latin và High Valyrian. Nếu nghi ngờ, đổi gốc trước khi công bố.
- Đối chiếu bên ngoài chỉ để loại trừ trùng/nhận nhầm, không dùng từ tra được làm nguồn, khuôn dẫn xuất hay bằng chứng để hợp thức hóa gốc vay. Ghi đúng phạm vi đã kiểm tra; nếu chưa kiểm tra nguồn ngoài, nói rõ điều đó và không tuyên bố đã xác minh.
- Khi nghiên cứu phương pháp, ưu tiên tài liệu gốc có tác giả/tổ chức rõ ràng, hướng dẫn học thuật hoặc tài liệu chính thức của kho dữ liệu/repository. Xác minh tiêu đề, tác giả/tổ chức, phiên bản (nếu có), URL, giấy phép nếu được công bố và ngày truy cập; đánh giá nội dung hữu ích, giới hạn và mức phù hợp với Vëžari. Nếu không xác minh được một chi tiết, ghi là chưa xác minh thay vì suy đoán.
- Tóm lược bằng lời của mình; không chép nguyên văn hướng dẫn, skill, prompt, checklist hay tài liệu có bản quyền. Không xem số sao GitHub hoặc nội dung do AI tạo là bằng chứng chất lượng duy nhất.

## Rà tính nhất quán
- Kiểm tra chính tả, IPA, trọng âm, cấu trúc âm tiết, ranh giới hình vị, nghĩa, từ loại, hình thái và bản dịch theo các tài liệu chính thức.
- Kiểm tra câu mẫu chỉ dùng từ đã công bố và hình vị đã định nghĩa; đối chiếu từng gloss với quy tắc ngữ pháp.
- Rà tác động chéo giữa âm vị, ngữ pháp, từ điển và câu mẫu trong cùng lượt sửa khi phạm vi được phép.
- Xác nhận tỷ trọng **35/25/20/20** vẫn thể hiện qua đặc điểm hệ thống, không bị diễn giải thành tỷ lệ vay mượn.

## Danh sách kiểm tra trước khi hoàn tất
- [ ] Đã đọc `AGENTS.md`, bốn tài liệu `sources/` và các tài liệu chính thức liên quan trước khi sửa.
- [ ] Bốn nguồn nội bộ chỉ là kho đặc tính/khuôn âm, không phải từ điển; mọi gốc mới được tạo độc lập.
- [ ] Đã ghi IPA, từ loại, nghĩa, thao tác tạo và phạm vi rà trùng cho mục từ mới.
- [ ] Nguồn nghiên cứu có trích dẫn và giới hạn phù hợp; giấy phép hoặc chi tiết chưa xác minh được ghi đúng mức.
- [ ] Không có từ vay/trùng đáng ngờ, phụ tố/từ chức năng chưa định nghĩa hoặc tuyên bố tra cứu chưa thực hiện.
- [ ] Quy tắc, mục từ, gloss và ví dụ nhất quán; các tài liệu phụ thuộc được rà trong phạm vi cho phép.
- [ ] Tỷ trọng 35/25/20/20 được giữ nguyên; chỉ sửa Markdown và không tạo mã nguồn, quy trình terminal hay thay đổi ngoài phạm vi.

## Nguồn tham khảo phương pháp
Đã truy cập **2026-12-12**. Các nguồn dưới đây dùng để tổng hợp phương pháp, không phải nguồn từ vựng hay hình thái cho Vëžari.

- Mark Rosenfelder, *The Language Construction Kit*: [zompist.com/kit.html](https://www.zompist.com/kit.html). Hữu ích về thứ tự thiết kế âm thanh–từ vựng–ngữ pháp và ghi thành ngữ liệu; trang ghi © 1996, 2012, không thấy giấy phép mở được nêu. Đây là hướng dẫn thực hành của một tác giả, không phải chuẩn quy phạm.
- Steven Moran và Daniel McCloy (biên tập), *PHOIBLE 2.0* (2019), Max Planck Institute for the Science of Human History: [phoible.org](https://phoible.org). Dữ liệu và bảng ánh xạ CC BY 4.0; mã repository MIT. Hữu ích để tham khảo kiểm kê âm vị và lần theo nguồn dữ liệu, nhưng các phân tích/nguồn có thể khác nhau; không dùng làm danh sách gốc từ.
- Matthew S. Dryer và Martin Haspelmath (biên tập), *WALS Online* (2013; bộ dữ liệu v2020.6), Max Planck Institute for Evolutionary Anthropology: [wals.info](https://wals.info/). CC BY 4.0. Dùng để đối chiếu đặc điểm cấu trúc và tìm chương/tác giả gốc; mô tả typology không phải công thức bắt buộc cho Vëžari.
- Christine Beier và Lev Michael (2022), “Managing Lexicography Data: A Practical, Principled Approach Using FLEx,” trong *The Open Handbook of Linguistic Data Management*, MIT Press: [trang chương](https://lx.berkeley.edu/publications/managing-lexicography-data-practical-principled-approach-using-flex-fieldworks-language), [sách mở](https://doi.org/10.7551/mitpress/12200.001.0001). Sách ghi giấy phép CC BY-NC. Hữu ích về tính liên kết giữa từ điển, văn bản và phân tích ngữ pháp cũng như tính hợp lệ dữ liệu; ví dụ dựa trên tài liệu ngôn ngữ thực địa và quy trình FLEx, nên chỉ chuyển hóa nguyên tắc, không áp dụng máy móc công cụ/quy trình đó.
