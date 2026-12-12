# NGUỒN TÌM KIẾM — Kho tài nguyên nghiên cứu và kỹ năng cho Agents

> Mục đích: tập hợp nguồn tham khảo, bộ kỹ năng (Agent Skills), cơ sở dữ liệu, công cụ và tài liệu đa ngành phục vụ nghiên cứu, thiết kế, mô hình hóa, kiểm định và phát triển ngôn ngữ nhân tạo trong dự án Language.
>
> **Phạm vi:** ngôn ngữ học là lõi; toán học, logic, khoa học tự nhiên, khoa học máy tính, triết học, lịch sử, xã hội học, nhân học, tâm lý học, nghệ thuật và các ngành khác cung cấp phương pháp hoặc hệ thống khái niệm.
>
> **Nguyên tắc:** đây là danh mục nguồn để khảo sát, không phải danh sách đã cài đặt hay đã xác nhận tương thích với Junie Lite. Trước khi dùng, Agent phải đọc hướng dẫn, kiểm tra cấu trúc, giấy phép, ngày cập nhật, phụ thuộc và khả năng tương thích.

## 1. Quy tắc sử dụng nguồn

1. Ưu tiên tài liệu học thuật, tổ chức chuyên môn, cơ sở dữ liệu có phương pháp công bố rõ ràng và kho mã nguồn có giấy phép minh bạch.
2. Không xem nội dung do AI tạo, bài đăng diễn đàn hoặc README quảng bá là bằng chứng học thuật nếu chưa kiểm chứng.
3. Với mỗi nguồn được sử dụng, ghi lại: tên, URL, tác giả/tổ chức, phiên bản hoặc ngày truy cập, giấy phép (nếu có), nội dung đã dùng và mức độ tin cậy.
4. Không sao chép toàn bộ tài liệu có bản quyền vào kho. Chỉ lưu liên kết, trích dẫn ngắn hợp lý, ghi chú do dự án tự viết và dữ liệu được phép tái sử dụng.
5. Phân biệt rõ: (a) dữ kiện được nguồn xác nhận; (b) suy luận của Agent; (c) quyết định thiết kế do dự án tự đặt ra.
6. Không áp dụng máy móc mô hình của một ngành sang ngôn ngữ học. Mọi phép tương tự giữa ngôn ngữ và toán/vật lý/sinh học phải nêu rõ giới hạn.
7. Mọi thay đổi quy tắc của ngôn ngữ phải có lý do, ví dụ, kiểm thử và lịch sử thay đổi.

## 2. Agent Skills — ngôn ngữ học và sáng tạo ngôn ngữ

### 2.1. Sáng tạo ngôn ngữ nhân tạo (Conlang)

- [jwynia/agent-skills — Conlang skill](https://github.com/jwynia/agent-skills)
  - Kỹ năng: [trang mô tả Conlang](https://www.skills.sh/jwynia/agent-skills/conlang)
  - Trọng tâm: hệ âm vị, cấu trúc âm tiết, tính nhất quán âm thanh và từ vựng mẫu.
  - Cài riêng kỹ năng: `npx skills add https://github.com/jwynia/agent-skills --skill conlang`
  - Lưu ý: hướng tới ngôn ngữ hư cấu; cần mở rộng và kiểm chứng nếu dùng cho ngôn ngữ có ngữ pháp, lịch sử và ngữ nghĩa đầy đủ.

### 2.2. Ngôn ngữ học tính toán và nghiên cứu ngôn ngữ

- [MAGIC Agent Skills — tìm hiểu kho và cấu trúc kỹ năng](https://github.com/Votee-AI/magic-agent-skills)
  - Cần kiểm tra trực tiếp trạng thái kho, danh sách kỹ năng và giấy phép trước khi chọn.
- [Ryukijano/agent-skills](https://github.com/Ryukijano/agent-skills)
  - Nguồn kỹ năng liên quan AI và ngôn ngữ học; cần chọn đúng thư mục chuyên ngành, không mặc định toàn bộ kho đều là kỹ năng ngôn ngữ học.
- [WALS — World Atlas of Language Structures](https://wals.info/)
  - Cơ sở dữ liệu so sánh đặc điểm cấu trúc của các ngôn ngữ trên thế giới.
- [PHOIBLE](https://phoible.org/)
  - Cơ sở dữ liệu về hệ thống âm vị của các ngôn ngữ.
- [Glottolog](https://glottolog.org/)
  - Danh mục ngôn ngữ, họ ngôn ngữ, tài liệu và thông tin phân loại.
- [SIL Linguistics Glossary](https://glossary.sil.org/)
  - Thuật ngữ ngôn ngữ học.
- [Leipzig Glossing Rules](https://www.eva.mpg.de/lingua/resources/glossing-rules.php)
  - Quy ước chú giải hình thái và cấu trúc ngữ pháp.
- [International Phonetic Association](https://www.internationalphoneticassociation.org/)
  - Tài liệu và chuẩn Bảng ký hiệu ngữ âm quốc tế (IPA).
- [CLDF — Cross-Linguistic Data Formats](https://cldf.clld.org/)
  - Chuẩn dữ liệu có cấu trúc cho nghiên cứu so sánh liên ngôn ngữ.

### 2.3. Những mảng kỹ năng ngôn ngữ học cần tìm hoặc tự xây dựng

- Ngữ âm học (phonetics): cấu âm, âm học, phổ âm, thanh điệu, trọng âm, ngữ điệu.
- Âm vị học (phonology): âm vị, biến thể âm, cấu trúc âm tiết, quy tắc âm vị.
- Hình thái học (morphology): hình vị, biến tố, phái sinh, kết hợp từ.
- Cú pháp học (syntax): trật tự từ, cấu trúc cụm từ, quan hệ cú pháp.
- Ngữ nghĩa học (semantics): nghĩa từ vựng, nghĩa câu, phạm trù và quan hệ nghĩa.
- Ngữ dụng học (pragmatics): hàm ý, hành vi ngôn từ, ngữ cảnh.
- Từ nguyên học (etymology): nguồn gốc và biến đổi từ.
- Ngôn ngữ học lịch sử: biến đổi âm, ngữ pháp hóa, vay mượn, phân nhánh.
- Ngôn ngữ học so sánh: đối chiếu hệ thống nguồn và quy luật tương ứng.
- Ngôn ngữ học xã hội: phương ngữ, đăng ký, biến thể xã hội, xưng hô.
- Ngôn ngữ học tâm lý: tiếp nhận, ghi nhớ, xử lý và sản sinh ngôn ngữ.
- Từ điển học: định nghĩa, từ loại, ví dụ, nhãn phong cách, quan hệ từ.
- Văn tự học và chính tả: hệ chữ, chính tả, chuyển tự, lịch sử chữ viết.
- Ngôn ngữ học ngữ liệu: xây dựng, gán nhãn, truy vấn và thống kê ngữ liệu.
- Ngôn ngữ học tính toán: phân đoạn, phân tích hình thái/cú pháp, mô hình hóa và đánh giá.

## 3. Agent Skills — toán học, logic và phương pháp hình thức

- [PositiveLoss/math-skills](https://github.com/PositiveLoss/math-skills)
  - Bộ 162 kỹ năng toán học cho nghiên cứu, chứng minh, mô hình hóa, tính toán và Lean 4; đọc từng `SKILL.md` và kiểm tra phụ thuộc.
- [tdupu/agent-skills-public](https://github.com/tdupu/agent-skills-public)
  - Kỹ năng cho nhà nghiên cứu toán: LaTeX, kiểm tra toán học, Lean, phần mềm toán và quy trình nghiên cứu.
- [VeryMath/AI4Math-Lean-Agents](https://github.com/VeryMath/AI4Math-Lean-Agents)
  - Kỹ năng hình thức hóa và kiểm chứng định lý bằng Lean 4.
- [vltanh/formalize-math-paper](https://github.com/vltanh/formalize-math-paper)
  - Quy trình chuyển kết quả trong bài báo toán học thành chứng minh Lean 4 và đối chiếu với bài gốc.
- [amelieloher/math-paper-skills](https://github.com/amelieloher/math-paper-skills)
  - Kỹ năng viết bài toán học bằng LaTeX và xây dựng tài liệu trực quan có kiểm tra.
- [SIL-Math? — không đưa vào danh mục cho tới khi xác minh được nguồn chính thức.]

### Các nhánh toán học có thể ứng dụng

- Logic mệnh đề và logic vị từ: phạm vi, phủ định, lượng từ, điều kiện và suy luận.
- Lý thuyết tập hợp: phân loại từ, phạm trù và quan hệ khái niệm.
- Đại số và đại số trừu tượng: phép kết hợp, phép biến đổi và cấu trúc hình thái.
- Lý thuyết nhóm: nghiên cứu các phép biến đổi có tính đối xứng; chỉ dùng khi có mô hình phù hợp.
- Toán rời rạc và tổ hợp: cấu trúc quy tắc, khả năng kết hợp và sinh câu.
- Lý thuyết đồ thị: mạng lưới từ vựng, quan hệ nghĩa và từ nguyên.
- Xác suất và thống kê: tần suất âm/từ, độ phân bố và đánh giá ngữ liệu.
- Lý thuyết thông tin: entropy, độ dư thừa, khả năng phân biệt và hiệu quả mã hóa.
- Tối ưu hóa: lựa chọn phương án thiết kế theo các tiêu chí được định nghĩa.
- Lý thuyết độ phức tạp: chi phí xử lý và độ phức tạp của quy tắc.
- Lý thuyết phạm trù: hướng nghiên cứu mô hình hóa ánh xạ giữa các cấu trúc; không phải yêu cầu bắt buộc.
- Toán hình thức và Lean 4: kiểm chứng các mệnh đề có thể biểu diễn chính xác.

## 4. Agent Skills — khoa học tự nhiên và kỹ thuật

### 4.1. Bộ kỹ năng tổng hợp

- [BuildHarbor/sciagent-skills](https://github.com/BuildHarbor/sciagent-skills)
  - 40 kỹ năng trong 11 nhóm: sinh học, hóa học, vật liệu, vật lý, thiên văn, học máy, thống kê, khoa học Trái Đất, dữ liệu và nghiên cứu có thể tái lập.
- [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)
  - Hơn 280 kỹ năng nghiên cứu: tổng quan tài liệu, thiết kế nghiên cứu, phân tích dữ liệu, sinh học, hóa học, vật lý, học máy, quản lý trích dẫn và phản biện.
  - Hướng dẫn theo lĩnh vực: [Research skills by field](https://github.com/KalarisLabs/research-agent-skills/blob/main/docs/guides/by-field.md)
  - Danh mục kỹ năng: [README](https://github.com/KalarisLabs/research-agent-skills)
- [UMich-FATML/claude-scientific-skills](https://github.com/UMich-FATML/claude-scientific-skills)
  - Bộ kỹ năng khoa học, kỹ thuật, phân tích và viết nghiên cứu; kiểm tra trạng thái, giấy phép và khả năng tương thích trước khi dùng.
- [AwaWeii/kdense_scientific-agent-skills](https://github.com/AwaWeii/kdense_scientific-agent-skills)
  - Bộ kỹ năng nghiên cứu khoa học và cơ sở dữ liệu chuyên ngành; cần đánh giá phạm vi và điều kiện sử dụng từng kỹ năng.

### 4.2. Vật lý và thiên văn

- [SciAgent Skills — danh mục vật lý và thiên văn](https://github.com/BuildHarbor/sciagent-skills)
- [Research Agent Skills — hướng dẫn theo lĩnh vực](https://github.com/KalarisLabs/research-agent-skills/blob/main/docs/guides/by-field.md)
- [Astropy](https://www.astropy.org/)
  - Hệ sinh thái Python cho thiên văn học.
- [Qiskit](https://www.ibm.com/quantum/qiskit)
  - Công cụ lập trình và nghiên cứu điện toán lượng tử.
- [QuTiP](https://qutip.org/)
  - Công cụ mô phỏng hệ lượng tử.
- Mảng cần nghiên cứu: cơ học, nhiệt động lực học, điện từ học, quang học, âm học, thuyết tương đối, vật lý thống kê, vật lý lượng tử, thiên văn học.

### 4.3. Hóa học và khoa học vật liệu

- [RDKit](https://www.rdkit.org/)
  - Hóa tin học và biểu diễn phân tử.
- [DeepChem](https://deepchem.io/)
  - Học máy cho hóa học và sinh học.
- [pymatgen](https://pymatgen.org/)
  - Phân tích và mô hình hóa vật liệu.
- Mảng cần nghiên cứu: hóa học đại cương, vô cơ, hữu cơ, hóa lý, hóa lượng tử, hóa sinh, hóa học vật liệu, động học và cân bằng phản ứng.

### 4.4. Sinh học và khoa học sự sống

- [Biopython](https://biopython.org/)
  - Công cụ tin sinh học.
- [Scanpy](https://scanpy.readthedocs.io/)
  - Phân tích dữ liệu biểu hiện gene đơn bào.
- [scvi-tools](https://scvi-tools.org/)
  - Mô hình xác suất cho dữ liệu sinh học đơn bào.
- Mảng cần nghiên cứu: tiến hóa, di truyền, sinh học phân tử, sinh thái, thần kinh học, sinh lý học và sinh học hệ thống.

### 4.5. Khoa học Trái Đất và môi trường

- [GeoPandas](https://geopandas.org/)
  - Phân tích dữ liệu không gian địa lý.
- [Astropy](https://www.astropy.org/)
  - Dữ liệu và tính toán thiên văn.
- Mảng cần nghiên cứu: địa chất, địa lý tự nhiên, khí hậu, hải dương học, địa mạo, bản đồ học và sinh thái học.

## 5. Agent Skills — khoa học máy tính, dữ liệu và trí tuệ nhân tạo

- [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)
  - Có kỹ năng về học máy, xử lý dữ liệu, đồ thị tri thức, RAG, đánh giá mô hình và nghiên cứu AI.
- [BuildHarbor/sciagent-skills](https://github.com/BuildHarbor/sciagent-skills)
  - Có kỹ năng về tính toán khoa học, thống kê, quản lý dữ liệu và nghiên cứu có thể tái lập.
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - Tài liệu và mã nguồn học cách xây dựng mô hình ngôn ngữ lớn từ đầu; đây là tài nguyên học tập/kỹ thuật, không phải bộ Agent Skills.
- [Hugging Face — NLP Course](https://huggingface.co/learn/nlp-course)
  - Tài liệu về xử lý ngôn ngữ tự nhiên và mô hình ngôn ngữ.
- [NLTK](https://www.nltk.org/)
  - Công cụ xử lý ngôn ngữ tự nhiên và ngữ liệu.
- [spaCy](https://spacy.io/)
  - Công cụ xử lý văn bản, phân tích cú pháp và gán nhãn.
- [Universal Dependencies](https://universaldependencies.org/)
  - Bộ hướng dẫn và dữ liệu chú giải cú pháp liên ngôn ngữ.
- [Wikidata](https://www.wikidata.org/)
  - Dữ liệu tri thức có cấu trúc.
- [Neo4j Graph Data Science](https://neo4j.com/docs/graph-data-science/current/)
  - Công cụ phân tích đồ thị tri thức.
- Mảng cần nghiên cứu: ngôn ngữ hình thức, máy tự động, trình biên dịch, cấu trúc dữ liệu, cơ sở dữ liệu, thuật toán, học máy, xử lý ngôn ngữ tự nhiên, mô hình ngữ nghĩa, đồ thị tri thức, mật mã và bảo mật.

## 6. Triết học, lịch sử, xã hội và nhân văn

Các lĩnh vực này thường cần nguồn học thuật và bộ hướng dẫn nghiên cứu hơn là một gói kỹ năng đơn lẻ. Có thể dùng các bộ kỹ năng nghiên cứu tổng hợp ở mục 4 để hỗ trợ tìm tài liệu, tổng quan và kiểm chứng.

### 6.1. Triết học

- Siêu hình học và bản thể học.
- Nhận thức luận.
- Logic học và triết học logic.
- Triết học ngôn ngữ.
- Triết học tâm trí.
- Đạo đức học.
- Triết học khoa học.
- Mỹ học.
- Triết học chính trị.
- Hiện tượng học và thông diễn học.

Nguồn tra cứu:
- [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/)
- [Internet Encyclopedia of Philosophy](https://iep.utm.edu/)
- [PhilPapers](https://philpapers.org/)

### 6.2. Lịch sử, văn minh và khảo cổ

- Lịch sử thế giới, lịch sử khu vực và lịch sử văn minh.
- Lịch sử chữ viết, văn tự học, cổ ngữ học.
- Khảo cổ học và lịch sử vật chất.
- Lịch sử tư tưởng, khoa học, tôn giáo và chính trị.
- Nghiên cứu tiếp xúc văn hóa và giao lưu ngôn ngữ.

Nguồn tra cứu:
- [Perseus Digital Library](https://www.perseus.tufts.edu/)
- [Internet Archive](https://archive.org/)
- [World History Encyclopedia](https://www.worldhistory.org/)
- [Europeana](https://www.europeana.eu/)

### 6.3. Nhân học, xã hội học và chính trị học

- Nhân học văn hóa và nhân học ngôn ngữ.
- Dân tộc học và nghiên cứu cộng đồng.
- Xã hội học, phân tầng xã hội và thiết chế.
- Chính trị học, nhà nước, quyền lực và ngoại giao.
- Kinh tế học, trao đổi, sở hữu và lao động.
- Nhân khẩu học và di cư.

Nguồn tra cứu:
- [SAGE Research Methods](https://methods.sagepub.com/)
- [Our World in Data](https://ourworldindata.org/)
- [World Bank Open Data](https://data.worldbank.org/)

### 6.4. Tâm lý học và khoa học nhận thức

- Tâm lý học nhận thức, tâm lý học ngôn ngữ.
- Trí nhớ, tri giác, chú ý và học tập.
- Tâm lý học phát triển và tâm lý học xã hội.
- Khoa học thần kinh nhận thức.
- Ra quyết định và hành vi.

Nguồn tra cứu:
- [APA](https://www.apa.org/)
- [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [PsyArXiv](https://psyarxiv.com/)

## 7. Nghệ thuật, văn học, âm nhạc và biểu đạt

- [Poetry Foundation](https://www.poetryfoundation.org/)
  - Thơ ca và thi pháp.
- [Project Gutenberg](https://www.gutenberg.org/)
  - Tác phẩm văn học thuộc phạm vi được cung cấp miễn phí.
- [Internet Archive](https://archive.org/)
  - Tài liệu số và sách lịch sử.
- [IMSLP](https://imslp.org/)
  - Bản nhạc và tài liệu âm nhạc công cộng theo điều kiện giấy phép cụ thể.
- Mảng cần nghiên cứu: thi pháp, tu từ học, âm nhạc học, nhạc lý, thanh nhạc, văn học so sánh, mỹ học, nghệ thuật trình diễn, kiến trúc và ký hiệu học.

## 8. Luật, kinh tế, y học và các lĩnh vực ứng dụng

- [World Bank Open Data](https://data.worldbank.org/) — dữ liệu kinh tế và phát triển.
- [OECD Data](https://data.oecd.org/) — dữ liệu kinh tế, xã hội và chính sách.
- [WHO](https://www.who.int/) — thuật ngữ và thông tin y tế công cộng.
- [PubMed](https://pubmed.ncbi.nlm.nih.gov/) — tài liệu y sinh.
- [WIPO](https://www.wipo.int/) — sở hữu trí tuệ và hệ thống sáng chế.
- [United Nations Digital Library](https://digitallibrary.un.org/) — tài liệu và thuật ngữ của Liên Hợp Quốc.
- Các mảng có thể khảo cứu: luật học, kinh tế học, y học, giáo dục học, quân sự học, quản trị, nông nghiệp, hàng hải và ngoại giao.

## 9. Công cụ và chuẩn dữ liệu cho dự án

- [Git](https://git-scm.com/doc) — quản lý phiên bản.
- [Markdown Guide](https://www.markdownguide.org/) — chuẩn và cách viết Markdown.
- [JSON Schema](https://json-schema.org/) — kiểm tra cấu trúc dữ liệu.
- [SQLite](https://www.sqlite.org/docs.html) — cơ sở dữ liệu gọn nhẹ.
- [Python](https://docs.python.org/3/) — xử lý ngữ liệu và tự động hóa.
- [SymPy](https://docs.sympy.org/latest/index.html) — tính toán đại số ký hiệu.
- [Lean 4](https://lean-lang.org/) — chứng minh hình thức.
- [Jupyter](https://docs.jupyter.org/) — sổ tay tính toán và nghiên cứu.
- [TEI Guidelines](https://tei-c.org/guidelines/) — chuẩn mã hóa văn bản học thuật và nhân văn số.
- [CLDF](https://cldf.clld.org/) — chuẩn dữ liệu so sánh liên ngôn ngữ.

## 10. Gợi ý phân công Agents

| Agent | Nhiệm vụ chính | Ngành/nguồn ưu tiên |
|---|---|---|
| Research Coordinator | Chia nhiệm vụ, quản lý nguồn và tổng hợp | Research Agent Skills |
| Linguist | Thiết kế và phân tích hệ thống ngôn ngữ | WALS, PHOIBLE, SIL, Leipzig |
| Conlang Architect | Đề xuất cấu trúc ngôn ngữ nhân tạo | Conlang skill |
| Phonetician | Âm học và cấu âm | IPA, PHOIBLE |
| Morphologist | Hình thái và cấu tạo từ | Ngôn ngữ học hình thái |
| Syntactician | Cú pháp và cấu trúc câu | UD, WALS |
| Semanticist | Nghĩa và hệ thống khái niệm | Triết học, ngữ nghĩa học |
| Lexicographer | Từ điển, định nghĩa và ví dụ | Ngữ liệu, từ điển học |
| Etymologist | Từ nguyên và lịch sử từ | Glottolog, tài liệu lịch sử |
| Mathematician | Mô hình hóa và thống kê | math-skills, Lean |
| Logician | Kiểm tra suy luận và mệnh đề | Logic hình thức |
| Scientific Researcher | Thẩm định mô hình khoa học | SciAgent, Research Agent Skills |
| Philosopher | Phân tích khái niệm và phạm trù | SEP, IEP, PhilPapers |
| Historian | Lịch sử văn hóa và biến đổi | Perseus, thư viện số |
| Anthropologist | Ngữ cảnh văn hóa và xã hội | Nhân học, dân tộc học |
| Cognitive Scientist | Khả năng học, nhớ và xử lý ngôn ngữ | Tâm lý học, khoa học nhận thức |
| Computational Linguist | Dữ liệu, phân tích và công cụ ngôn ngữ | NLTK, spaCy, UD |
| Knowledge Engineer | Từ điển dữ liệu và đồ thị tri thức | Wikidata, Neo4j |
| Auditor | Kiểm tra nhất quán, nguồn và giấy phép | Tất cả nguồn |

## 11. Nguyên tắc thiết kế riêng cho Language

### 11.1. Giữ cố định tỷ lệ nguồn ngôn ngữ

Định hướng hiện tại của dự án:

- Tiếng Nga: 35%.
- Tiếng Việt: 25%.
- Tiếng Latin: 20%.
- High Valyrian: 20%.

Các ngành khác chỉ đóng góp phương pháp nghiên cứu, mô hình, cách phân loại và hệ thống khái niệm. Không tự ý thay đổi tỷ lệ nguồn ngôn ngữ.

### 11.2. Không nhầm mô hình khoa học với quy luật ngôn ngữ

Ví dụ:
- Dùng lý thuyết đồ thị để biểu diễn quan hệ từ vựng không có nghĩa ngôn ngữ tự nhiên vận hành như một đồ thị thuần túy.
- Dùng vật lý âm học để phân tích âm thanh không có nghĩa quy tắc âm vị có thể suy ra hoàn toàn từ vật lý.
- Dùng logic để kiểm tra mệnh đề không có nghĩa mọi phát ngôn đời thường đều tuân theo logic hình thức.
- Dùng tiến hóa sinh học làm phép so sánh không chứng minh ngôn ngữ tiến hóa giống sinh vật.

### 11.3. Quy trình đánh giá một nguồn hoặc kỹ năng

Mỗi nguồn mới cần được ghi nhận theo mẫu:

| Trường | Nội dung |
|---|---|
| Tên | Tên nguồn/kỹ năng |
| URL | Địa chỉ chính thức |
| Loại | Skill, mã nguồn, sách, bài báo, dữ liệu, công cụ |
| Ngành | Ngành chuyên môn |
| Mục đích | Nhiệm vụ có thể hỗ trợ |
| Tác giả/tổ chức | Chủ thể chịu trách nhiệm |
| Giấy phép | Điều kiện sử dụng |
| Tình trạng | Chưa xem / Đã xem / Đã thử / Đã chấp nhận / Loại |
| Hạn chế | Phạm vi và rủi ro |
| Ngày kiểm tra | Ngày truy cập gần nhất |

## 12. Lệnh cài đặt tham khảo

Các lệnh sau chỉ là ví dụ cho công cụ cài Agent Skills; không chạy đồng loạt. Chọn kỹ năng sau khi đã đọc nội dung và kiểm tra tương thích.

```bash
# Conlang
npx skills add https://github.com/jwynia/agent-skills --skill conlang

# Toán học
git clone https://github.com/PositiveLoss/math-skills.git

# Kỹ năng nghiên cứu toán
git clone https://github.com/tdupu/agent-skills-public.git

# Nghiên cứu khoa học đa ngành
git clone https://github.com/BuildHarbor/sciagent-skills.git
git clone https://github.com/KalarisLabs/research-agent-skills.git

# Kỹ năng Lean 4
git clone https://github.com/VeryMath/AI4Math-Lean-Agents.git
git clone https://github.com/vltanh/formalize-math-paper.git
```

## 13. Trạng thái và bảo trì danh mục

- Danh mục này là điểm khởi đầu, không phải danh sách toàn bộ tri thức nhân loại.
- Một liên kết có trong danh mục không đồng nghĩa nội dung đã được đọc, xác minh đầy đủ hoặc được phê duyệt.
- Khi phát hiện liên kết hỏng, kho lưu trữ bị lưu trữ, giấy phép thay đổi hoặc nội dung không đúng mô tả, phải cập nhật trạng thái.
- Nên bổ sung ngày kiểm tra và ghi chú phiên bản khi Agent thực sự khảo sát một nguồn.
- Ưu tiên thêm nguồn chính thức và nguồn học thuật gốc thay vì các trang tổng hợp không rõ xuất xứ.

---
*Tệp danh mục nguồn của dự án Language. Cập nhật dần theo quá trình khảo cứu và kiểm chứng.*
