# KỊCH BẢN THUYẾT TRÌNH 15 PHÚT — PHẦN GITHUB (THÀNH VIÊN 2)

> **Người trình bày:** Thành viên 2 (TV2) — **Lê Tuấn Kiệt** (MSSV: `0024417193`)  
> **Chủ đề:** GitHub, Quy trình Cộng tác & GitHub Actions CI/CD cho ASP.NET Web Forms (.NET Framework 4.8.1)  
> **Thời lượng mục tiêu:** **15 phút** (11 phút trình bày slide + 3 phút 15 giây Demo Live + 45 giây tổng kết & chuyển tiếp)  
> **Tốc độ nói chuẩn:** ~130–140 từ/phút (nói rõ ràng, có nhịp nghỉ khi chuyển slide và thao tác demo)  
> **Slide sử dụng:** Phần 4 ([phan4-github.tex](../Slide_LaTeX/phan4-github.tex)) & Phần 5 ([phan5-github-actions.tex](../Slide_LaTeX/phan5-github-actions.tex))

---

## BẢNG PHÂN BỔ THỜI GIAN (TIMELINE 15 PHÚT)

| Mốc thời gian | Thời lượng | Nội dung chính | Slide / Tài nguyên chiếu |
|---|---|---|---|
| **00:00 – 01:00** | 1 phút | Chuyển tiếp từ TV1 & Tổng quan hệ sinh thái GitHub (8 tính năng) | Slide *GitHub là gì?* |
| **01:00 – 02:30** | 1.5 phút | Quản lý tiến độ nhóm: Issues, Projects (Kanban) & Wiki | Slide *Issues, Projects và Wiki* + `hinh4-1-kanban-project.png` |
| **02:30 – 04:30** | 2 phút | Fork vs Branch & Vòng đời Pull Request + Inline Review | Slide *Fork và branch*, *Vòng đời Pull Request* + `hinh4-3-pull-request-diff.png` |
| **04:30 – 06:00** | 1.5 phút | Kiểm soát chất lượng: Protected Branch / Rulesets & `CODEOWNERS` | Slide *Review code và protected branch*, `hinh4-5-repository-rulesets.png`, *CODEOWNERS* |
| **06:00 – 09:00** | 3 phút | GitHub Actions CI/CD cho ASP.NET 4.8.1 & Vì sao bắt buộc `windows-latest` | Slide Phần 5 (*workflow/job/step/runner*, *Pipeline CI*, `hinh4-6`, *Windows runner*) |
| **09:00 – 11:00** | 2 phút | Bảo mật: Secrets, Secret Scanning (`GH009`), Dependabot, CodeQL & hệ sinh thái | Slide *Secrets và Environments* (`hinh4-8`), *Bảo mật*, `hinh4-11-push-protection-block.png` |
| **11:00 – 14:15** | 3.25 phút | **DEMO LIVE:** Push nhánh → Mở PR → Ruleset chặn → Approve → Actions xanh → Merge | Trình duyệt GitHub + Git Bash + `hinh4-7-actions-build-artifact.png` |
| **14:15 – 15:00** | 0.75 phút | Chốt Takeaway TV2 & Chuyển giao sang TV3 (GitLab) | Slide *Demo TV2* / Slide chuyển phần |

---

## CHUẨN BỊ TRƯỚC KHI LÊN BỤC (CHECKLIST 2 PHÚT)

- **Tab 1:** Repository GitHub của nhóm (`MinhTriTM/TuHoc_ASPX` hoặc repo demo `AspxDemo_NET481`), mở sẵn tab **Pull requests**.
- **Tab 2:** Tab **Actions** (để sẵn một lần chạy xanh gần nhất làm phương án dự phòng nếu mạng chậm).
- **Tab 3:** Giao diện **Settings → Rules → Rulesets** và **Settings → Secrets and variables → Actions**.
- **Terminal / Git Bash:** Đứng sẵn ở nhánh `feature/github-actions`, đã chỉnh sẵn 1 thay đổi nhỏ hợp lệ trên `Default.aspx` (hoặc đã commit sẵn chỉ chờ `git push`).
- **Tài khoản phụ / TV1 hoặc TV3:** Mở sẵn tab PR trên máy bên cạnh để bấm **Approve** ngay khi TV2 mở PR trong phần Demo Live.

---

## NỘI DUNG THUYẾT TRÌNH CHI TIẾT TỪNG PHÚT

### PHẦN 1: CHUYỂN TIẾP & TỔNG QUAN HỆ SINH THÁI GITHUB (00:00 – 01:00)

- **Slide chiếu:** *GitHub là gì?*

> **Lời nói gợi ý:**  
> *"Kính thưa Thầy/Cô và các bạn, em là Lê Tuấn Kiệt — Thành viên 2. Vừa rồi bạn TV1 đã giúp chúng ta hiểu rõ cách Git hoạt động trên máy cá nhân với 3 vùng và các nhánh local. Tuy nhiên, khi một nhóm 3 người cùng phát triển đồ án ASP.NET Web Forms, chỉ dùng Git trên máy cục bộ là chưa đủ: chúng ta cần một nơi lưu trữ tập trung, cần quy trình kiểm tra chéo để không ai vô tình đẩy code lỗi lên nhánh chính, và cần máy chủ tự động biên dịch kiểm chứng.*  
>
> *Đó chính là vai trò của **GitHub**. Nếu Git là công cụ quản lý phiên bản phân tán ở máy cá nhân, thì GitHub là nền tảng cộng tác và tự động hóa DevOps xoay quanh Git. Trên màn hình là 8 tính năng cốt lõi của hệ sinh thái GitHub mà nhóm em đã nghiên cứu và áp dụng: từ quản lý công việc với **Issues & Projects**, cộng tác code qua **Pull Requests**, tự động hóa build với **Actions**, lưu trữ gói với **Packages**, xuất bản tài liệu với **Pages**, bảo mật với **Security**, môi trường cloud **Codespaces** và trợ lý AI **Copilot**. Trong 15 phút tới, em xin tập trung vào những phần cốt lõi nhất gắn trực tiếp với đồ án ASPX .NET Framework 4.8.1 của nhóm."*

---

### PHẦN 2: QUẢN LÝ DỰ ÁN VỚI ISSUES, PROJECTS & WIKI (01:00 – 02:30)

- **Slide chiếu:** *Issues, Projects và Wiki* → chuyển sang *Minh họa: Bảng Kanban Projects quản lý đồ án ASPX* (`hinh4-1-kanban-project.png`).

> **Lời nói gợi ý:**  
> *"Đầu tiên là khâu tổ chức công việc. Thay vì nhắn tin giao việc rời rạc qua Zalo hay dùng thêm Trello, nhóm em quản lý toàn bộ tiến độ ngay trên GitHub bằng **Issues** và **Projects**.*  
>
> *Mỗi đầu việc — ví dụ làm trang `DangNhap.aspx`, sửa lỗi kết nối SQL hay viết workflow CI — đều được tạo thành một **Issue** có người phụ trách (`Assignee`), nhãn phân loại (`bug`, `enhancement`, `documentation`) và mốc thời gian (`Milestone`).*  
>
> *(Chuyển slide sang hình Kanban `hinh4-1`)* Như Thầy/Cô và các bạn thấy trên ảnh chụp thực tế bảng **GitHub Projects** của nhóm: mọi Issue được đưa lên bảng Kanban 4 cột **Todo → In Progress → Review → Done**. Điểm rất hay là tính năng liên kết tự động: chỉ cần trong mô tả Pull Request, thành viên ghi từ khóa `Closes #12` hoặc `Fixes #12`, thì ngay khi code được duyệt và gộp vào nhánh chính, Issue số 12 sẽ tự động đóng lại và thẻ trên bảng Kanban tự nhảy sang cột **Done**."*

---

### PHẦN 3: FORK VS BRANCH & VÒNG ĐỜI PULL REQUEST (02:30 – 04:30)

- **Slide chiếu:** *Fork và branch* → *Vòng đời Pull Request* → *Minh họa: Giao diện Pull Request & Diff mã nguồn* (`hinh4-3-pull-request-diff.png`).

> **Lời nói gợi ý:**  
> *"Tiếp theo là câu hỏi kỹ thuật hay gặp: Khi nào dùng **Fork**, khi nào dùng **Branch**?*  
> ***Fork** là nhân bản toàn bộ repository sang tài khoản cá nhân, phù hợp cho dự án mã nguồn mở khi người ngoài không có quyền ghi vào repo gốc. Còn với đồ án nhóm 3 người — tất cả đều là cộng tác viên chính thức — dùng **Branch + Pull Request** trên cùng một repository là tối ưu hơn hẳn vì dùng chung Issues, chung Secrets và chung một luồng CI/CD.*  
>
> *(Chuyển slide Vòng đời PR)* Để giữ cho nhánh `main` luôn chạy được, nhóm em áp dụng vòng đời **Pull Request (PR)** gồm 5 bước chuẩn:*  
> *1. Tạo nhánh mới từ `develop` hoặc `main`, ví dụ `feature/dang-nhap`.*  
> *2. Code và commit theo chuẩn Conventional Commits, rồi `git push` nhánh lên GitHub.*  
> *3. Mở một **Pull Request** đề nghị gộp code.*  
> *4. Hai yếu tố bắt buộc phải xảy ra song song: đồng đội **Review code** và hệ thống **GitHub Actions** chạy kiểm tra tự động.*  
> *5. Chỉ khi vừa có **Approve** từ đồng đội vừa có **tích xanh CI**, PR mới được phép **Merge**.*  
>
> *(Chuyển slide `hinh4-3`)* Trên màn hình là giao diện **Files changed** của một Pull Request thực tế. Reviewer có thể so sánh từng dòng thêm (màu xanh) và dòng xóa (màu đỏ), bôi đen ngay tại dòng code C# hoặc thẻ `.aspx` bị sai để bình luận **Inline Review** hoặc gửi **Suggest change** cho tác giả sửa trực tiếp."*

---

### PHẦN 4: BẢO VỆ NHÁNH — PROTECTED BRANCH, RULESETS & CODEOWNERS (04:30 – 06:00)

- **Slide chiếu:** *Review code và protected branch* → *Minh họa: Cấu hình Repository Rulesets* (`hinh4-5-repository-rulesets.png`) → *CODEOWNERS tự động gán reviewer*.

> **Lời nói gợi ý:**  
> *"Nhưng làm sao để bảo đảm không ai 'quên' quy trình mà gõ `git push origin main` thẳng lên nhánh chính? Giải pháp là thiết lập **Protected Branch** hoặc phiên bản nâng cao mới hơn là **Repository Rulesets**.*  
>
> *(Chỉ vào hình `hinh4-5`)* Như cấu hình Rulesets trên slide, nhóm em khóa cứng nhánh `main` với 3 rào chắn:*  
> *- Thứ nhất: **Require a pull request before merging** — chặn tuyệt đối mọi lệnh push trực tiếp, kể cả force push.*  
> *- Thứ hai: **Require approvals** — bắt buộc có ít nhất 1 thành viên khác đọc và bấm duyệt.*  
> *- Thứ ba: **Require status checks to pass** — bắt buộc job build của GitHub Actions phải báo xanh. Nếu code thiếu dấu chấm phẩy hay thiếu file `.designer.cs`, nút Merge sẽ bị khóa xám hoàn toàn.*  
>
> *(Chuyển slide CODEOWNERS)* Ngoài ra, nhóm còn tạo tệp `.github/CODEOWNERS` để phân quyền review tự động theo file: chẳng hạn ai sửa `*.aspx` hoặc `*.master` thì hệ thống tự gắn TV1 review giao diện; còn ai đụng vào `Web.config` hay `.github/workflows/` thì tự động yêu cầu TV2 kiểm tra."*

---

### PHẦN 5: CHUYÊN ĐỀ SÂU — GITHUB ACTIONS CI/CD CHO ASPX 4.8.1 (06:00 – 09:00)

- **Slide chiếu:** *GitHub Actions: workflow, job, step, runner* → *Pipeline CI cho ASPX 4.8.1* → *Minh họa: Pipeline GitHub Actions chạy xanh* (`hinh4-6-actions-pipeline-green.png`) → *Vì sao ASPX 4.8.1 bắt buộc Windows runner*.

> **Lời nói gợi ý:**  
> *"Bây giờ em xin đi vào phần trọng tâm kỹ thuật của TV2: **GitHub Actions CI/CD cho ASP.NET Web Forms 4.8.1**.*  
> *Về cấu trúc, một pipeline GitHub Actions gồm 5 thành phần: tệp **Workflow** YAML đặt trong `.github/workflows/`; sự kiện kích hoạt **Trigger (`on`)** như `push` hoặc `pull_request`; các **Jobs** thực thi tác vụ; **Runner (`runs-on`)** là máy ảo chạy job; và chuỗi các **Steps** bên trong.*  
>
> *(Chuyển slide Pipeline YAML & `hinh4-6`)* Ở đây có một điểm kỹ thuật cực kỳ quan trọng dành riêng cho môn học của chúng ta: **Tại sao phải dùng `runs-on: windows-latest` mà không dùng `ubuntu-latest` với lệnh `dotnet build`?**  
> *Bởi vì `.NET Core` hay `.NET 8` chạy đa nền tảng được, nhưng **ASP.NET Web Forms (.NET Framework 4.8.1)** là công nghệ gắn chặt với hệ điều hành Windows. Nó phụ thuộc vào thư viện `System.Web`, các assembly hệ thống trong Windows GAC và bộ biên dịch **MSBuild** đầy đủ của Visual Studio. Nếu chạy `dotnet build` trên Linux, pipeline sẽ báo lỗi ngay lập tức vì không hiểu cấu trúc project Web Forms cổ điển.*  
>
> *Do đó, workflow của nhóm chạy trên `windows-latest` theo đúng 5 bước chuẩn:*  
> *1. `actions/checkout@v4`: kéo mã nguồn về máy ảo.*  
> *2. `microsoft/setup-msbuild@v2` và `nuget/setup-nuget@v2`: nạp công cụ MSBuild và NuGet CLI.*  
> *3. **Tối ưu tốc độ bằng `actions/cache@v4`**: Đây là mẹo giúp tiết kiệm rất nhiều thời gian. Vì mỗi lần chạy máy ảo đều trắng, nếu tải lại hàng trăm MB gói NuGet mỗi lần build sẽ mất 3–4 phút. Nhờ cache theo mã băm của file `packages.config`, khi thư viện không đổi, bước `nuget restore` gần như tức thì, kéo tổng thời gian pipeline xuống chỉ còn khoảng **40–50 giây**.*  
> *4. Chạy `msbuild` với cấu hình `Release` để biên dịch toàn bộ `.sln` và đóng gói Web Publish.*  
> *5. Cuối cùng, dùng `actions/upload-artifact@v4` xuất ra tệp nén `aspx-deployable-package.zip` lưu giữ 7 ngày, sẵn sàng tải về triển khai lên IIS."*

---

### PHẦN 6: BẢO MẬT & HỆ SINH THÁI MỞ RỘNG (09:00 – 11:00)

- **Slide chiếu:** *Secrets và Environments* → *Minh họa: Quản lý biến môi trường bảo mật* (`hinh4-8-secrets-variables.png`) → *Bảo mật: secret scanning, Dependabot, CodeQL* → *Minh họa: Push Protection (GH009)* (`hinh4-11-push-protection-block.png`).

> **Lời nói gợi ý:**  
> *"Một lỗi rất nguy hiểm của sinh viên khi làm đồ án ASPX là để nguyên mật khẩu SQL Server trong `connectionStrings` của file `Web.config` rồi đẩy lên GitHub công khai.*  
>
> *(Chỉ vào `hinh4-8`)* Quy tắc của nhóm em là file `Web.config` trên Git chỉ giữ chuỗi mẫu, còn chuỗi kết nối thật được lưu trong **Settings → Secrets and variables → Actions** (ví dụ biến `DB_CONNECTION_STRING`). Giá trị Secret được mã hóa, chỉ giải mã trong bộ nhớ runner lúc chạy và tự động bị che thành dấu `***` nếu có ai in ra log.*  
>
> *(Chuyển slide Bảo mật & `hinh4-11`)* Ngoài ra, GitHub Advanced Security cung cấp 3 lớp phòng thủ tự động:*  
> *- **Secret Scanning & Push Protection**: Như hình `GH009` trên màn hình, nếu một thành viên lỡ commit chuỗi mật khẩu hoặc token vào code, ngay lúc gõ `git push`, GitHub sẽ chặn đứng từ cửa ngõ và báo lỗi đỏ, không cho mã bí mật lọt lên server.*  
> *- **Dependabot**: Tự động rà soát `packages.config`, phát hiện gói NuGet cũ có lỗ hổng bảo mật CVE và tự mở PR đề xuất nâng cấp.*  
> *- **CodeQL**: Quét phân tích mã tĩnh (SAST) trong code C# để cảnh báo sớm lỗi SQL Injection hay XSS.*  
>
> *Bên cạnh đó, hệ sinh thái GitHub còn hỗ trợ **GitHub Packages** để chia sẻ thư viện `.nupkg` nội bộ, **GitHub Pages** để host tài liệu đồ án, **Codespaces** để sửa nhanh tài liệu trên trình duyệt và **Copilot** hỗ trợ gợi ý code C# và thẻ ASPX."*

---

### PHẦN 7: DEMO LIVE THỰC CHIẾN (11:00 – 14:15)

- **Slide chiếu:** *Demo TV2: PR và pipeline xanh* (sau đó chuyển sang cửa sổ Trình duyệt & Git Bash; cuối demo chiếu nhanh *Minh họa: Gói Build Artifact* `hinh4-7-actions-build-artifact.png` nếu cần giải thích thêm).

> **Thao tác & Lời nói gợi ý (6 bước gọn, dứt khoát):**
>
> **Bước 1 — Push nhánh & Mở PR (45 giây):**  
> *(Mở Git Bash)* *"Sau đây em xin phép Demo Live trực tiếp trên repo của nhóm. Hiện em đang ở nhánh `feature/github-actions` với một chỉnh sửa nhỏ trên giao diện. Em thực hiện đẩy nhánh lên GitHub bằng lệnh `git push origin feature/github-actions`."*  
> *(Chuyển sang trình duyệt GitHub)* *"Ngay lập tức GitHub hiện thông báo **Compare & pull request**. Em bấm tạo PR với tiêu đề theo chuẩn Conventional Commits `feat(ui): cap nhat giao dien trang chu`, kèm dòng `Closes #...` trong mô tả."*
>
> **Bước 2 — Chỉ ra Rulesets đang khóa Merge (30 giây):**  
> *(Cuộn xuống cuối trang PR)* *"Thầy/Cô có thể thấy lúc này nút **Merge pull request** đang bị khóa màu xám. Lý do là Rulesets đang yêu cầu hai điều kiện: ít nhất 1 Approve từ đồng đội và pipeline CI phải chạy xong với trạng thái xanh."*
>
> **Bước 3 — Theo dõi GitHub Actions chạy trên Windows (45 giây):**  
> *(Mở tab Actions / bấm Details)* *"Em bấm vào tab Actions để xem workflow `CI ASPX 4.8.1` đang chạy trên runner `windows-latest`. Các bước lần lượt đi qua: Checkout → Setup MSBuild → Setup NuGet → Cache Hit → Restore → MSBuild Release → Upload Artifact."* *(Đợi tích xanh xuất hiện).*
>
> **Bước 4 — Review & Approve từ thành viên khác (30 giây):**  
> *(Nhờ TV1/TV3 bấm Approve trên máy bên cạnh, rồi F5 trang PR)* *"Bạn thành viên trong nhóm đã kiểm tra tab Files changed và bấm **Approve**. Đồng thời CI cũng đã báo **tích xanh**."*
>
> **Bước 5 — Squash & Merge + Dọn nhánh (30 giây):**  
> *"Bây giờ nút Merge đã chuyển sang màu xanh lục. Em chọn **Squash and merge** để gộp toàn bộ commit của nhánh tính năng thành 1 commit sạch sẽ trên nhánh chính, sau đó bấm **Delete branch** để giữ repo gọn gàng."*
>
> **Bước 6 — Kiểm chứng Artifact (15 giây):**  
> *(Bấm vào lần chạy Actions vừa xong, cuộn xuống mục Artifacts)* *"Cuối cùng, ở phần **Artifacts**, hệ thống đã sinh ra gói `aspx-deployable-package.zip` sẵn sàng để triển khai lên máy chủ IIS."*

> **Dự phòng sự cố khi Demo Live (nếu xảy ra):**
> - *Nếu Actions xếp hàng (queue) quá 30 giây:* Không đứng đợi chết thời gian — chuyển ngay sang Tab 2 (lần chạy xanh đã mở sẵn trước đó) để chỉ từng step log và Artifact, giải thích cơ chế tương tự.
> - *Nếu mất mạng:* Dùng ngay các slide ảnh chụp thực tế (`hinh4-3`, `hinh4-5`, `hinh4-6`, `hinh4-7`) để thuyết minh trọn vẹn 6 bước.

---

### PHẦN 8: TỔNG KẾT TV2 & CHUYỂN TIẾP SANG TV3 (14:15 – 15:00)

> **Lời nói gợi ý:**  
> *"Tóm lại, qua phần trình bày và demo vừa rồi, thông điệp cốt lõi của GitHub mà nhóm em rút ra là: **Pull Request + Review chéo + GitHub Actions CI xanh** chính là lưới an toàn giúp bảo vệ nhánh chính và loại bỏ hoàn toàn câu nói 'trên máy em vẫn chạy bình thường'.*  
>
> *Tuy nhiên, GitHub không phải lựa chọn duy nhất. Với những doanh nghiệp hoặc đồ án cần tự cài đặt server riêng (self-hosted), quản lý CI/CD tích hợp sâu ngay trong một nền tảng duy nhất thì sao? Xin mời bạn **Đoàn Minh Trí (TV3)** tiếp tục phần trình bày về **GitLab**, bảng so sánh đối chiếu giữa GitHub và GitLab, cũng như quy trình làm việc chuẩn của nhóm 3 người. Em xin cảm ơn Thầy/Cô và các bạn đã lắng nghe!"*

---

## GHI CHÚ BẤM GIỜ KHI TỔNG DUYỆT

1. **Ngưỡng cảnh báo:** Nếu đến phút **06:00** mà chưa vào được phần **GitHub Actions**, hãy nói gọn lại phần `CODEOWNERS` (chỉ nhắc 1 câu) để giữ đủ **3 phút** cho GitHub Actions — đây là phần ăn điểm kỹ thuật cao nhất của TV2.
2. **Ngưỡng vào Demo:** Chậm nhất **11:15** phải bấm `git push` bước vào Demo Live. Nếu cần rút ngắn, có thể gộp phần Packages/Pages/Codespaces/Copilot thành 1 câu liệt kê ở cuối Phần 6.
