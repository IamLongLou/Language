# NGUỒN TÌM KIẾM — Danh mục nguồn tự động cho Agents

> **Mục tiêu:** Agent phải tự tìm, truy vấn, tải, đọc, phân tích và lưu dữ liệu. Không tạo danh sách trang web chỉ để con người mở đọc.
>
> **Đối tượng chạy:** Junie Lite trong RustRover và các Agent có quyền chạy lệnh, truy cập mạng, đọc/ghi tệp. Tệp này là đặc tả vận hành và danh mục đầu vào; nó không tự cấp quyền mạng hay tự cài công cụ.

## 0. Quy tắc cốt lõi

1. Chỉ xếp nguồn vào danh mục chính nếu có ít nhất một cách truy cập máy đọc được: API, tải dữ liệu, Git, gói dữ liệu hoặc giao thức truy vấn.
2. Trang web chỉ có giao diện đọc tay được chuyển xuống mục **Nguồn dự phòng**, không được coi là nguồn tự động.
3. Không ghi nguồn là `READY` khi chưa chạy thử truy vấn/tải thành công. Trạng thái mặc định của nguồn mới là `NOT_TESTED`.
4. Ưu tiên theo thứ tự: API chính thức → dữ liệu tải hàng loạt → Git/repository → giao thức tìm kiếm/thu thập được phép → trình duyệt tự động.
5. Không vượt đăng nhập, CAPTCHA, paywall, giới hạn kỹ thuật hoặc điều khoản sử dụng. Khi bị chặn, tìm API/dữ liệu thay thế và báo rõ.
6. Mọi dữ liệu phải lưu nguồn gốc, URL/điểm cuối, thời gian truy cập, phiên bản, giấy phép và tham số truy vấn.
7. Phân biệt dữ liệu gốc, nội dung đã xử lý, suy luận của Agent và quyết định thiết kế do dự án đặt ra.

## 1. Điều kiện bắt buộc trong môi trường Agent

Trước khi nghiên cứu, Agent tự kiểm tra các khả năng sau và báo thiếu gì, không giả định đã có:

| Khả năng | Công cụ gợi ý | Mục đích |
|---|---|---|
| Truy cập HTTP/HTTPS | `curl`, Python `httpx` hoặc `requests` | Gọi API, tải tệp |
| Quản lý mã nguồn | `git` | Clone, pull, kiểm tra phiên bản |
| Xử lý dữ liệu | Python, `pandas`, `pyarrow` | CSV, TSV, JSON, XML, Parquet |
| Đọc tài liệu | `pymupdf`, `python-docx`, bộ đọc HTML/Markdown | Trích xuất tài liệu |
| Dữ liệu ngôn ngữ | `pycldf`, `cldfbench`, `pandas` | Đọc CLDF và ngữ liệu |
| Tìm kiếm mã nguồn | GitHub REST API hoặc GitHub CLI | Quét kho và tệp kỹ năng |
| Trình duyệt tự động (phụ) | Playwright | Chỉ dùng khi không có API/tệp dữ liệu và trang cho phép |

### Kiểm tra môi trường

Chạy trong terminal của dự án:

```bash
python --version
git --version
curl --version
python -c "import httpx, pandas; print('httpx/pandas: OK')"
```

Nếu thiếu thư viện Python:

```bash
python -m pip install httpx pandas pyyaml beautifulsoup4 pypdf pymupdf pycldf cldfbench
```

Không tự ý cài gói vào môi trường toàn cục nếu dự án đang dùng môi trường ảo. Ưu tiên tạo/cập nhật `requirements.txt` hoặc dùng môi trường ảo của dự án.

## 2. Nguồn dữ liệu ngôn ngữ học — có thể tải và xử lý

### 2.1. PHOIBLE — kho dữ liệu âm vị

- Trang dữ liệu: https://phoible.org/download
- Kho mã và dữ liệu: https://github.com/phoible/dev
- Tệp dữ liệu: https://github.com/phoible/dev/tree/master/data
- Cách lấy: tải bản phát hành hoặc clone Git; đọc CSV/CLDF.
- Định dạng: CSV, RData, CLDF.
- Dùng cho: kho âm vị, đặc trưng âm, so sánh hệ thống âm.
- Lưu ý: ưu tiên bản phát hành ổn định, không mặc định nhánh phát triển là bản trích dẫn chính thức.
- Giấy phép dữ liệu được nêu trong kho PHOIBLE; phải lưu thông tin trích dẫn và giấy phép theo bản lấy về.

### 2.2. WALS — dữ liệu đặc điểm cấu trúc ngôn ngữ

- Trang tải: https://wals.info/download
- Kho CLDF: https://github.com/cldf-datasets/wals
- Cách lấy: tải dữ liệu hoặc clone kho CLDF.
- Định dạng: CLDF và tệp dữ liệu đi kèm.
- Dùng cho: trật tự từ, loại hình học, đặc điểm âm vị và ngữ pháp.
- Lưu ý: giữ thông tin nguồn của từng đặc điểm; không biến xu hướng thống kê thành quy tắc bắt buộc cho ngôn ngữ mới.

### 2.3. Glottolog — phân loại và thư mục ngôn ngữ

- Trang tải: https://glottolog.org/meta/downloads
- Kho dữ liệu: https://github.com/glottolog/glottolog
- Dữ liệu CLDF: https://github.com/glottolog/glottolog-cldf
- Công cụ Python: https://github.com/glottolog/pyglottolog
- Cách lấy: tải bản phát hành CLDF hoặc clone kho; dùng `pyglottolog` khi cần truy cập dữ liệu bằng Python.
- Dùng cho: mã ngôn ngữ, họ/ngữ hệ, phương ngữ, tài liệu mô tả và định danh.

### 2.4. Universal Dependencies — ngữ liệu hình thái và cú pháp

- Trang dự án: https://universaldependencies.org/
- Tổ chức kho dữ liệu: https://github.com/UniversalDependencies
- Các bản phát hành: https://github.com/UniversalDependencies
- Cách lấy: clone kho treebank phù hợp hoặc tải dữ liệu từ kho phát hành.
- Định dạng thường gặp: CoNLL-U.
- Dùng cho: từ loại, đặc trưng hình thái, quan hệ phụ thuộc cú pháp, đối chiếu Nga và các ngôn ngữ có treebank.
- Lưu ý: giấy phép khác nhau theo từng treebank; kiểm tra riêng từng kho.

### 2.5. OPUS — ngữ liệu song song

- Trang dữ liệu: https://opus.nlpl.eu/
- Công cụ: https://github.com/Helsinki-NLP/OpusTools
- Cách lấy: dùng công cụ tải OPUS hoặc tải bộ ngữ liệu cụ thể.
- Dùng cho: đối chiếu Nga–Việt và các ngôn ngữ khác, tìm cặp câu, thống kê cách dịch.
- Lưu ý: giấy phép phụ thuộc từng corpus; không gộp tất cả dữ liệu thành một giấy phép chung.

### 2.6. Hugging Face Datasets — tìm và tải tập dữ liệu

- Tài liệu: https://huggingface.co/docs/datasets/
- API Hub: https://huggingface.co/docs/hub/api
- Cách lấy: API Hub, thư viện `datasets`, hoặc tải tệp từ kho dữ liệu.
- Dùng cho: tìm ngữ liệu, mô hình, tập dữ liệu âm thanh/văn bản và dữ liệu đa ngôn ngữ.
- Lưu ý: kiểm tra thẻ dữ liệu, giấy phép, nguồn gốc và điều kiện sử dụng của từng bộ.

### 2.7. CLDF — chuẩn dữ liệu ngôn ngữ học

- Trang chuẩn: https://cldf.clld.org/
- Công cụ: https://github.com/cldf
- Thư viện Python: https://github.com/cldf/pycldf
- Cách lấy: cài `pycldf`/`cldfbench`, đọc các bộ dữ liệu CLDF.
- Dùng cho: chuẩn hóa và trao đổi dữ liệu so sánh liên ngôn ngữ.

## 3. API truy vấn tri thức và công trình khoa học

| Nguồn | Điểm truy cập máy đọc được | Agent có thể làm |
|---|---|---|
| OpenAlex | https://api.openalex.org/works?search=phonology&per-page=5 | Tìm bài báo, tác giả, chủ đề; JSON |
| Crossref | https://api.crossref.org/works?query.title=phonology&rows=5 | Tra DOI và siêu dữ liệu xuất bản |
| Wikidata SPARQL | https://query.wikidata.org/sparql | Truy vấn thực thể và quan hệ có cấu trúc |
| NCBI E-utilities | https://eutils.ncbi.nlm.nih.gov/entrez/eutils/ | Tìm và lấy bản ghi PubMed/NCBI |
| Europe PMC | https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=phonology&format=json | Tìm bài báo và siêu dữ liệu y sinh |
| Zenodo | https://zenodo.org/api/records/?q=linguistics | Tìm bản ghi, tập dữ liệu và tệp |
| arXiv | https://export.arxiv.org/api/query?search_query=all:phonology&max_results=5 | Tìm siêu dữ liệu bài nghiên cứu |
| Internet Archive | https://archive.org/advancedsearch.php?q=linguistics&output=json | Tìm siêu dữ liệu tài liệu số |
| World Bank | https://api.worldbank.org/v2/country/all/indicator/SP.POP.TOTL?format=json | Dữ liệu dân số, kinh tế, xã hội |
| NASA | https://api.nasa.gov/ | API khoa học không gian; một số điểm cần khóa |
| PubChem | https://pubchem.ncbi.nlm.nih.gov/rest/pug/ | Dữ liệu hợp chất và hóa học |
| OpenAlex API docs | https://developers.openalex.org/ | Tài liệu truy vấn, lọc, phân trang |

**Quy tắc:** API có thể thay đổi, giới hạn tốc độ hoặc yêu cầu khóa. Agent phải kiểm tra phản hồi HTTP, tài liệu hiện hành và điều kiện truy cập trước khi chạy tác vụ lớn.

## 4. Kho kỹ năng cho Agents — phải quét nội dung kho, không chỉ mở trang

Các địa chỉ dưới đây là **kho ứng viên cần kiểm tra**. Không khẳng định tất cả đang hoạt động, có đúng kỹ năng như mô tả hoặc tương thích Junie. Agent phải clone/đọc cây tệp và xác minh.

### 4.1. Ngôn ngữ học và sáng tạo ngôn ngữ

- https://github.com/jwynia/agent-skills
- https://github.com/Votee-AI/magic-agent-skills
- https://github.com/Ryukijano/agent-skills

Tìm trong kho: `SKILL.md`, `README.md`, `references/`, `scripts/`, `examples/`. Ưu tiên kỹ năng về phonetics, phonology, morphology, syntax, semantics, pragmatics, historical linguistics, corpus linguistics, lexicography và conlang.

### 4.2. Toán học, logic và chứng minh hình thức

- https://github.com/PositiveLoss/math-skills
- https://github.com/tdupu/agent-skills-public
- https://github.com/VeryMath/AI4Math-Lean-Agents
- https://github.com/vltanh/formalize-math-paper
- https://github.com/amelieloher/math-paper-skills

Tìm kỹ năng về logic, đại số, lý thuyết tập hợp, toán rời rạc, thống kê, xác suất, lý thuyết thông tin, đồ thị, tối ưu hóa, LaTeX và Lean 4.

### 4.3. Khoa học tự nhiên và nghiên cứu

- https://github.com/BuildHarbor/sciagent-skills
- https://github.com/KalarisLabs/research-agent-skills
- https://github.com/UMich-FATML/claude-scientific-skills
- https://github.com/AwaWeii/kdense_scientific-agent-skills

Tìm kỹ năng về vật lý, hóa học, sinh học, khoa học vật liệu, thiên văn, khoa học Trái Đất, phân tích dữ liệu, tổng quan tài liệu và khả năng tái lập nghiên cứu.

### 4.4. Khoa học máy tính và xử lý ngôn ngữ

- https://github.com/UniversalDependencies
- https://github.com/Helsinki-NLP/OpusTools
- https://github.com/nltk/nltk
- https://github.com/explosion/spaCy
- https://github.com/huggingface/datasets
- https://github.com/rasbt/LLMs-from-scratch

Phân biệt thư viện/phần mềm với Agent Skill. Chỉ gọi một thư mục là Skill khi có hướng dẫn thao tác dành cho Agent, không phải chỉ vì đó là một kho mã nguồn.

## 5. Nguồn đa ngành có thể truy vấn hoặc tải

| Ngành | Nguồn tự động | Hình thức |
|---|---|---|
| Triết học | https://philpapers.org/ | Tìm kiếm/siêu dữ liệu; kiểm tra quyền truy cập |
| Triết học | https://plato.stanford.edu/ | Nội dung web có cấu trúc; thu thập theo điều khoản |
| Lịch sử và văn bản cổ | https://www.perseus.tufts.edu/ | Tài nguyên số; kiểm tra API/dữ liệu tải theo bộ sưu tập |
| Nhân văn số | https://www.europeana.eu/en | API và dữ liệu mở theo bộ sưu tập |
| Khoa học xã hội | https://api.worldbank.org/ | API JSON/XML |
| Khoa học xã hội | https://ourworldindata.org/ | Dữ liệu tải xuống và kho GitHub https://github.com/owid |
| Kinh tế | https://sdmx.oecd.org/ | API SDMX |
| Tâm lý/y sinh | https://eutils.ncbi.nlm.nih.gov/ | API NCBI |
| Hóa học | https://pubchem.ncbi.nlm.nih.gov/rest/pug/ | API REST |
| Sinh học | https://www.ebi.ac.uk/biostudies/ | API và kho dữ liệu |
| Thiên văn | https://api.nasa.gov/ | API |
| Địa lý | https://www.naturalearthdata.com/downloads/ | Tải dữ liệu địa lý |
| Văn học | https://www.gutenberg.org/ | Tải văn bản theo điều kiện giấy phép từng tác phẩm |
| Âm nhạc | https://musicbrainz.org/doc/MusicBrainz_API | API siêu dữ liệu âm nhạc |
| Dữ liệu tri thức | https://query.wikidata.org/sparql | SPARQL |

Một số nguồn ở bảng này cần kiểm tra quyền truy cập hoặc cách tải theo từng bộ sưu tập; không mặc định rằng mọi nội dung trên trang đều được phép tải hàng loạt.

## 6. Quy trình quét kho GitHub tự động

Dùng GitHub REST API hoặc Git CLI. Với kho công khai, có thể clone trực tiếp; GitHub API có thể cần token khi vượt giới hạn ẩn danh.

### 6.1. Clone và lập danh mục

```bash
git clone --depth 1 https://github.com/OWNER/REPOSITORY.git
find REPOSITORY -type f \( -name "SKILL.md" -o -name "README.md" -o -name "AGENTS.md" \)
```

### 6.2. Quét nhiều kho ứng viên

Agent tạo danh sách kho từ mục 4, sau đó với từng kho:
1. Kiểm tra kho tồn tại, public/private, archived, nhánh mặc định, commit gần nhất và giấy phép.
2. Clone nông vào thư mục tạm riêng.
3. Lập cây thư mục; tìm tất cả `SKILL.md`, `README.md`, `AGENTS.md`, `references`, `scripts`, `assets`.
4. Đọc nội dung từng kỹ năng có liên quan; không chỉ đọc README cấp kho.
5. Trích xuất: tên kỹ năng, mô tả, hướng dẫn, đầu vào/đầu ra, công cụ phụ thuộc, lệnh, giấy phép, nền tảng tương thích.
6. Phân loại: `AGENT_SKILL`, `LIBRARY`, `DATASET`, `REFERENCE`, `NOT_RELEVANT`.
7. Tạo báo cáo và dẫn đường dẫn tệp/commit nguồn.
8. Không tự cài hoặc chạy script chưa kiểm tra. Không thực thi mã không tin cậy chỉ để đọc một kỹ năng.

### 6.3. Lệnh mẫu

```bash
mkdir -p .research/skills
cd .research/skills

git clone --depth 1 https://github.com/jwynia/agent-skills.git
git clone --depth 1 https://github.com/PositiveLoss/math-skills.git
git clone --depth 1 https://github.com/BuildHarbor/sciagent-skills.git
git clone --depth 1 https://github.com/KalarisLabs/research-agent-skills.git

find . -type f \( -name "SKILL.md" -o -name "AGENTS.md" -o -name "README.md" \) -print
```

## 7. Quy trình tìm kiếm và tải tài liệu tự động

Khi nhận yêu cầu nghiên cứu, Agent phải thực hiện chuỗi công việc sau, không dừng ở việc đưa danh sách liên kết:

1. Chuyển câu hỏi thành từ khóa và truy vấn theo từng ngành.
2. Gọi API tìm kiếm phù hợp (OpenAlex, Crossref, arXiv, NCBI, Wikidata...) và lấy kết quả dạng JSON/XML.
3. Phân trang đến giới hạn được yêu cầu; lưu truy vấn, thời điểm, mã phản hồi và số kết quả.
4. Lọc kết quả theo liên quan, ngày, loại tài liệu, ngôn ngữ và quyền truy cập.
5. Tải bản toàn văn chỉ khi có quyền truy cập hợp lệ; nếu chỉ có metadata/abstract thì ghi rõ.
6. Đọc PDF/HTML/tệp dữ liệu; trích xuất nội dung và tạo ghi chú có trích dẫn.
7. Đối chiếu các nguồn độc lập, đánh dấu bất đồng và thông tin chưa xác minh.
8. Lưu kết quả có cấu trúc và báo cáo để các Agent khác tái sử dụng.

### Cấu trúc lưu dữ liệu

```text
sources/
  nguontimkiem.md
data/
  raw/          # Dữ liệu gốc, không chỉnh sửa
  processed/    # Dữ liệu đã chuẩn hóa
  corpus/       # Ngữ liệu
  papers/       # Tài liệu được phép lưu
  metadata/     # URL, giấy phép, thời điểm, phiên bản, truy vấn
  reports/      # Báo cáo kết quả quét
.research/
  skills/       # Bản clone tạm để khảo sát kỹ năng
  manifests/    # Danh mục kho và kỹ năng đã phát hiện
```

## 8. Định dạng bắt buộc cho báo cáo quét

Mỗi lần quét tạo báo cáo Markdown hoặc JSON với các trường:

| Trường | Ý nghĩa |
|---|---|
| `source_name` | Tên nguồn |
| `source_url` | URL trang/kho |
| `access_method` | API / DATASET / GIT / CRAWL / BROWSER |
| `endpoint_or_path` | Điểm cuối API hoặc đường dẫn tệp |
| `status` | READY / PARTIAL / BLOCKED / NOT_TESTED / FAILED |
| `last_checked` | Thời điểm kiểm tra |
| `http_status` | Mã phản hồi nếu là HTTP |
| `format` | JSON / XML / CSV / CLDF / CoNLL-U / PDF / Markdown... |
| `license` | Giấy phép hoặc UNKNOWN |
| `pagination` | Cách phân trang hoặc NONE |
| `rate_limit` | Giới hạn đã biết hoặc UNKNOWN |
| `retrieved_items` | Số bản ghi/tệp đã lấy |
| `notes` | Lỗi, giới hạn, bước tiếp theo |

Không được tự điền `READY` nếu chưa có lần chạy thử thành công.

## 9. Phân công Agents

| Agent | Công việc thực thi |
|---|---|
| Source Scout | Tìm nguồn mới qua API tìm kiếm, GitHub và danh mục dữ liệu |
| API Researcher | Gọi API, phân trang, lọc và lưu phản hồi |
| Repository Scanner | Clone kho, quét cây tệp, đọc SKILL.md và kiểm tra giấy phép |
| Corpus Collector | Tải và chuẩn hóa ngữ liệu được phép sử dụng |
| Paper Researcher | Tìm metadata, abstract và toàn văn truy cập mở |
| Linguistics Analyst | Phân tích âm vị, hình thái, cú pháp, ngữ nghĩa và loại hình |
| Math/Logic Analyst | Mô hình hóa, thống kê, kiểm tra logic và chứng minh |
| Science Analyst | Khai thác dữ liệu khoa học theo chuyên ngành |
| Knowledge Curator | Khử trùng lặp, gắn nguồn, lưu dữ liệu có cấu trúc |
| Source Auditor | Kiểm tra nguồn, giấy phép, tính cập nhật và độ tin cậy |

## 10. Nguyên tắc riêng của dự án Language

Tỷ lệ nguồn ngôn ngữ hiện tại:
- Nga: 35%.
- Việt: 25%.
- Latin: 20%.
- High Valyrian: 20%.

Các ngành toán học, vật lý, hóa học, sinh học, triết học, lịch sử, xã hội học và khoa học máy tính đóng góp phương pháp, mô hình và hệ thống khái niệm; không tự ý thay đổi tỷ lệ nguồn ngôn ngữ.

Không biến dữ liệu thống kê thành quy tắc bắt buộc. Không lấy nội dung từ nguồn không rõ xuất xứ làm dữ kiện. Mọi đề xuất thay đổi ngữ âm, từ vựng, ngữ pháp hoặc ngữ nghĩa phải có căn cứ, ví dụ và kiểm thử.

## 11. Nguồn chỉ dùng dự phòng (không coi là tự động sẵn sàng)

Các bách khoa, trang tổ chức, trang sách và bài viết như APA, Stanford Encyclopedia of Philosophy, Internet Encyclopedia of Philosophy, Poetry Foundation, WHO, WIPO... có thể hữu ích để tìm hiểu, nhưng chỉ đưa vào luồng tự động khi Agent xác định được API, tệp tải, giao thức truy cập hợp lệ hoặc quyền dùng trình duyệt tự động. Nếu không có, chỉ ghi là nguồn tham khảo thủ công.

## 12. Tiêu chí hoàn thành một lượt nghiên cứu

Một lượt nghiên cứu chỉ được xem là hoàn thành khi Agent đã:
- Thực hiện truy vấn hoặc tải dữ liệu thực tế.
- Lưu kết quả vào thư mục dự án.
- Ghi nguồn, thời điểm, phiên bản và giấy phép.
- Đọc/phân tích dữ liệu đã lấy, không chỉ lưu URL.
- Tạo báo cáo tóm tắt, phát hiện chính, giới hạn và nguồn trích dẫn.
- Nêu rõ phần nào thất bại hoặc cần quyền truy cập bổ sung.

**Không chấp nhận đầu ra chỉ gồm danh sách trang web hoặc câu trả lời “hãy mở đường dẫn này”.**
