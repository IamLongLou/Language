# NGUỒN DỮ LIỆU CÓ THỂ LẤY TRỰC TIẾP

Danh sách này chỉ giữ nguồn có **điểm truy cập dữ liệu cụ thể**: API trả dữ liệu, kho Git chứa tệp dữ liệu, hoặc đường dẫn tải tập dữ liệu. Không đưa trang giới thiệu, trang bài viết hay trang chủ chung chung vào danh sách nguồn tải.

## 1. Ngữ liệu và dữ liệu ngôn ngữ

### PHOIBLE — dữ liệu âm vị
- Kho dữ liệu: https://github.com/phoible/dev
- Thư mục dữ liệu CSV: https://github.com/phoible/dev/tree/master/data
- Bản phát hành: https://github.com/phoible/dev/releases
- Dữ liệu tải hàng loạt: https://phoible.org/download
- Có tệp CSV/RData và dữ liệu CLDF. Dùng bản phát hành, không lấy nhánh đang phát triển làm bản dữ liệu cố định. citeturn579313search1turn579313search4turn579313search18

Lệnh lấy kho:
```bash
git clone https://github.com/phoible/dev.git
```

### WALS — đặc điểm loại hình ngôn ngữ
- Kho dữ liệu CLDF: https://github.com/cldf-datasets/wals
- Bản phát hành có tệp tải: https://github.com/cldf-datasets/wals/releases
- Giấy phép bộ dữ liệu trong kho: CC BY 4.0. citeturn579313search10turn579313search14

```bash
git clone https://github.com/cldf-datasets/wals.git
```

### Glottolog — mã ngôn ngữ, phân loại và thư mục
- Tải dữ liệu trực tiếp: https://glottolog.org/download
- Trang liệt kê bản tải và phiên bản: https://glottolog.org/meta/downloads
- Kho dữ liệu gốc: https://github.com/glottolog/glottolog
- Bộ dữ liệu CLDF: https://github.com/glottolog/glottolog-cldf
- Có CSV, RDF, SQL và CLDF; chọn tệp phù hợp để tải thay vì chỉ đọc trang tra cứu. citeturn579313search9turn579313search11

```bash
git clone https://github.com/glottolog/glottolog-cldf.git
```

### Universal Dependencies — dữ liệu hình thái và cú pháp
- Danh sách bản phát hành và gói tải: https://universaldependencies.org/download.html
- Dữ liệu tiếng Nga — SynTagRus: https://github.com/UniversalDependencies/UD_Russian-SynTagRus
- Dữ liệu tiếng Việt — VTB: https://github.com/UniversalDependencies/UD_Vietnamese-VTB
- Tệp dữ liệu là CoNLL-U, có thể tải trực tiếp từ GitHub hoặc clone kho. Giấy phép phải kiểm tra theo từng treebank. citeturn579313search5turn852162search0turn852162search1

```bash
git clone https://github.com/UniversalDependencies/UD_Russian-SynTagRus.git
git clone https://github.com/UniversalDependencies/UD_Vietnamese-VTB.git
```

### OPUS — ngữ liệu song song
- Cổng dữ liệu: https://opus.nlpl.eu/
- Công cụ tải/xử lý: https://github.com/Helsinki-NLP/OpusTools
- Lưu ý: phải chọn corpus và cặp ngôn ngữ cụ thể; giấy phép phụ thuộc từng corpus. Không coi trang chủ OPUS là tệp dữ liệu. 

## 2. API trả dữ liệu có cấu trúc

Các đường dẫn dưới đây là điểm truy vấn mẫu, không phải trang giới thiệu.

### OpenAlex — tìm bài nghiên cứu
- Truy vấn mẫu trả JSON: https://api.openalex.org/works?search=phonology&per_page=5
- API: https://api.openalex.org/
- Tài liệu: https://developers.openalex.org/
- API hỗ trợ lọc, tìm kiếm và phân trang; có giới hạn truy vấn. citeturn579313search7turn579313search2

### Crossref — siêu dữ liệu bài báo và DOI
- Truy vấn mẫu trả JSON: https://api.crossref.org/works?query.title=phonology&rows=5
- API: https://api.crossref.org/works
- Tài liệu: https://www.crossref.org/documentation/retrieve-metadata/rest-api/
- Dữ liệu gồm tiêu đề, tác giả, tạp chí, DOI và siêu dữ liệu xuất bản. citeturn579313search19turn579313search17

### Wikidata — truy vấn dữ liệu tri thức
- Điểm SPARQL: https://query.wikidata.org/sparql
- Tài liệu API: https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/API
- Gửi truy vấn SPARQL bằng HTTP GET/POST và nhận kết quả dạng máy đọc được. Với dữ liệu lớn, dùng bản dump thay vì truy vấn toàn bộ qua dịch vụ. citeturn579313search16turn579313search15

### Europe PMC — bài báo khoa học
- Truy vấn mẫu trả JSON: https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=linguistics&format=json
- API: https://www.ebi.ac.uk/europepmc/webservices/rest/
- Có thể tìm metadata, abstract và nội dung toàn văn thuộc phạm vi truy cập mở.

### NCBI / PubMed — bài báo y sinh
- API: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/
- Tài liệu: https://eutilities.github.io/site/
- Dùng các điểm ESearch/EFetch để tìm và lấy bản ghi; tuân thủ giới hạn truy vấn.

### Zenodo — bài nghiên cứu và tập dữ liệu
- Truy vấn mẫu: https://zenodo.org/api/records/?q=linguistics
- API: https://zenodo.org/api/
- Dữ liệu trả về có metadata và liên kết tệp đính kèm.

### Hugging Face — tìm bộ dữ liệu
- API tìm dữ liệu: https://huggingface.co/api/datasets?search=linguistics
- API tìm dữ liệu tiếng Nga: https://huggingface.co/api/datasets?search=russian
- API tìm dữ liệu tiếng Việt: https://huggingface.co/api/datasets?search=vietnamese
- Thư viện tải dữ liệu: https://huggingface.co/docs/datasets/
- Phải kiểm tra thẻ dữ liệu và giấy phép của từng bộ trước khi dùng.

## 3. Kho kỹ năng và mã nguồn Agent có thể clone

Đây là địa chỉ kho Git cụ thể, không phải trang quảng bá kỹ năng. Có thể clone để đọc toàn bộ tệp trong kho; sự tồn tại của kho không đồng nghĩa mọi thư mục đều là Agent Skill.

### Conlang và ngôn ngữ học
- https://github.com/jwynia/agent-skills

### Toán học và logic
- https://github.com/PositiveLoss/math-skills
- https://github.com/tdupu/agent-skills-public
- https://github.com/VeryMath/AI4Math-Lean-Agents
- https://github.com/vltanh/formalize-math-paper
- https://github.com/amelieloher/math-paper-skills

### Nghiên cứu khoa học đa ngành
- https://github.com/BuildHarbor/sciagent-skills
- https://github.com/KalarisLabs/research-agent-skills
- https://github.com/UMich-FATML/claude-scientific-skills
- https://github.com/AwaWeii/kdense_scientific-agent-skills

Lệnh clone mẫu:
```bash
git clone https://github.com/jwynia/agent-skills.git
git clone https://github.com/PositiveLoss/math-skills.git
git clone https://github.com/BuildHarbor/sciagent-skills.git
git clone https://github.com/KalarisLabs/research-agent-skills.git
```

## 4. API và tải dữ liệu GitHub

- Lấy cây tệp của một kho công khai: `https://api.github.com/repos/OWNER/REPO/git/trees/BRANCH?recursive=1`
- Lấy nội dung một tệp: `https://api.github.com/repos/OWNER/REPO/contents/PATH`
- Tìm kho: `https://api.github.com/search/repositories?q=agent+skills`
- Tài liệu cây Git: https://docs.github.com/en/rest/git/trees
- API công khai có thể gọi không cần đăng nhập trong giới hạn ẩn danh; token làm tăng hạn mức. citeturn579313search6

## 5. Lệnh thử truy cập trực tiếp

Chạy các lệnh này trong terminal của máy đang chạy Agent. Nếu lệnh lỗi, phải xem lỗi thực tế (DNS, timeout, TLS, HTTP 403/404/429...) thay vì kết luận chung chung rằng nguồn dùng được.

```bash
# API OpenAlex: phải nhận JSON
curl -fL "https://api.openalex.org/works?search=phonology&per_page=2"

# API Crossref: phải nhận JSON
curl -fL "https://api.crossref.org/works?query.title=phonology&rows=2"

# GitHub API: phải nhận JSON cây tệp
curl -fL "https://api.github.com/repos/phoible/dev/git/trees/master?recursive=1"

# Clone dữ liệu tiếng Nga và tiếng Việt
git clone --depth 1 https://github.com/UniversalDependencies/UD_Russian-SynTagRus.git
git clone --depth 1 https://github.com/UniversalDependencies/UD_Vietnamese-VTB.git

# Clone bộ dữ liệu âm vị
git clone --depth 1 https://github.com/phoible/dev.git
```

## 6. Phạm vi dữ liệu ngôn ngữ của dự án

Tỷ lệ nguồn ngôn ngữ hiện tại:
- Nga: 35%.
- Việt: 25%.
- Latin: 20%.
- High Valyrian: 20%.

Nguồn dữ liệu trên hỗ trợ khảo cứu, đối chiếu và xây dựng phương pháp. Chúng không tự cung cấp toàn bộ từ điển hoặc ngữ pháp của Latin và High Valyrian; hai nguồn này cần bộ từ vựng/ngữ liệu riêng có quyền truy cập rõ ràng.

---
