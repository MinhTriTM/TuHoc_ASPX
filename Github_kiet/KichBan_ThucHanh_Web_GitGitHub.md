# KỊCH BẢN THAO TÁC THỰC HÀNH TRÊN WEB `davucinst.me/git-github`

> **Địa chỉ web:** [https://davucinst.me/git-github/](https://davucinst.me/git-github/) — *Web Thực Hành Git & GitHub*  
> **Quy mô nội dung trên web:** Lộ trình thật **13 nhiệm vụ**, **100 bài tập**, **300 luyện lệnh**, **600 trắc nghiệm**, ôn câu sai, thi thử có giờ (20 câu · 15 phút) và xuất/nhập tiến độ JSON.  
> **Mục đích:** Kịch bản hướng dẫn thao tác từng bước để tự học, thực hành trên lớp hoặc trình diễn demo trước hội đồng/sinh viên.

---

## PHẦN 0: CHUẨN BỊ MÔI TRƯỜNG (TRƯỚC KHI THỰC HÀNH)

1. Mở trình duyệt truy cập: `https://davucinst.me/git-github/`.
2. Mở sẵn một cửa sổ **Git Bash** (hoặc Terminal/PowerShell) trên máy tính cá nhân để thực hiện phần *"làm thật trên repo `git-practice`"* trong tab **Lộ trình thật**.
3. Lưu ý cơ chế lưu dữ liệu: Tiến độ được lưu trực tiếp trên trình duyệt (`localStorage`). Nếu đổi máy hoặc xóa cache trình duyệt, cần dùng chức năng **Xuất tiến độ (JSON)** để sao lưu.

---

## PHẦN 1: KHỞI ĐỘNG TẠI TAB `Dashboard` (2 PHÚT)

**Mục tiêu:** Nắm tổng quan giao diện, chỉ số tiến độ và các lối tắt chính.

1. **Quan sát thanh chỉ số đầu trang & Dashboard:**
   - Kiểm tra 3 thẻ thống kê: **Bài tập đã xong** (`.../100`), **Lệnh đã làm đúng** (`.../300` kèm tỉ lệ %), **Điểm trắc nghiệm cao nhất**.
2. **Nhận diện 4 nút truy cập nhanh (`quickcard`):**
   - **Ôn câu sai:** Gom các câu lệnh chưa đúng và câu trắc nghiệm hay sai để luyện lại.
   - **Thi thử:** Mở nhanh bài thi giới hạn `20 câu · 15 phút`.
   - **Thành tích:** Xem `12 mốc để mở khóa` theo tiến độ học.
   - **Hướng dẫn giáo viên:** Xem hướng dẫn giao bài và theo dõi tiến độ học viên.
3. **Thao tác mẫu:**
   - Bấm nút **`Tiếp tục lộ trình ›`** (hoặc bấm trực tiếp vào tab **`Lộ trình thật`** trên thanh điều hướng).

---

## PHẦN 2: THỰC HÀNH THEO `Lộ trình thật` — 13 NHIỆM VỤ (10–15 PHÚT)

**Mục tiêu:** Thực hành đúng nguyên tắc **"làm hai lần"** của web: tập trên **terminal mô phỏng** trước, sau đó làm thật trên máy cá nhân và tick checklist nghiệm thu.

1. **Đọc thanh tiến độ Lộ trình:**
   - Quan sát phần trăm hoàn thành, số nhiệm vụ (`.../13 nhiệm vụ`), số mục kiểm tra và bước hiện tại của **terminal mô phỏng**.
2. **Thao tác bước 1 — Tập trên Terminal mô phỏng:**
   - Đọc yêu cầu của nhiệm vụ hiện tại (bắt đầu từ `git init` cho tới quy trình nhánh, remote GitHub, Pull Request, đóng góp open-source).
   - Nhập lệnh trực tiếp vào ô **terminal mô phỏng** ngay trên giao diện web để kiểm tra cú pháp và quan sát phản hồi an toàn (không sợ hỏng repo thật).
3. **Thao tác bước 2 — Làm thật trên máy cá nhân (`git-practice`):**
   - Chuyển sang cửa sổ **Git Bash / Terminal** trên máy.
   - Tạo/di chuyển vào thư mục `git-practice` và chạy lại đúng chuỗi lệnh vừa tập.
   - Đối chiếu output thật trên terminal với từng dòng mô tả trong nhiệm vụ.
4. **Thao tác bước 3 — Nghiệm thu bằng Checklist:**
   - Quay lại web, **tick chọn từng mục kiểm tra** sau khi đã xác nhận output thật đạt yêu cầu (lưu ý: hoàn thành nhiệm vụ được tính khi tick đủ checklist, không tính "đã đọc").

---

## PHẦN 3: LÀM `Bài tập` THỰC HÀNH (5–10 PHÚT)

**Mục tiêu:** Rèn thao tác theo từng kịch bản bài tập cụ thể trong ngân hàng 100 bài.

1. Chuyển sang tab **`Bài tập`**.
2. **Chọn chế độ hiển thị:**
   - Dùng **`Làm theo lượt`** nếu muốn tập trung giải gọn một nhóm bài nhỏ mỗi phiên.
   - Dùng **`Tất cả bài`** nếu muốn tìm nhanh một chủ đề cụ thể (ví dụ: nhánh, merge conflict, GitHub PR).
3. **Thao tác giải 1 bài tập:**
   - Bấm vào tiêu đề bài tập để mở rộng danh sách các bước.
   - Thực hiện tuần tự từng bước trên máy/GitHub và **bấm vào từng ô bước (`✓`)** để đánh dấu đã xong bước đó.
   - Nếu bí giữa chừng, bấm **`Xem gợi ý`** để xem hướng dẫn lệnh/cách làm.
   - Sau khi xong hết các bước, cập nhật **trạng thái bài tập** ở cuối thẻ bài.

---

## PHẦN 4: `Luyện lệnh` PHẢN XẠ TERMINAL (5 PHÚT)

**Mục tiêu:** Ghi nhớ chính xác cú pháp lệnh Git/GitHub từ ngân hàng 300 câu.

1. Chuyển sang tab **`Luyện lệnh`**.
2. **Thiết lập lượt luyện:**
   - Chọn số câu ở mục **`Số câu mỗi lượt`**: `5`, `10`, `15`, `20` hoặc `Tất cả 300` (khuyến nghị chọn **`10 câu`** cho một lượt thực hành nhanh).
   - Bấm **`Bắt đầu lượt`**.
3. **Thao tác trả lời:**
   - Đọc tình huống đề bài, gõ chính xác câu lệnh Git vào ô nhập liệu rồi bấm kiểm tra/Enter.
   - Lưu ý: Hệ thống chấm **không phân biệt chữ hoa/thường** và tự bỏ qua khoảng trắng thừa.
4. **Xử lý câu làm sai:**
   - Sau khi hết lượt, quay lại bấm **`Ôn câu chưa đúng`** (nút chỉ sáng lên khi có câu sai) để luyện lại riêng các lệnh còn nhầm cú pháp.

---

## PHẦN 5: `Trắc nghiệm` & `Thi thử 20 câu · 15 phút` (5–15 PHÚT)

**Mục tiêu:** Kiểm tra kiến thức lý thuyết và luyện tốc độ phản xạ dưới áp lực thời gian.

### Chế độ 1 — Luyện tập nhanh
1. Chuyển sang tab **`Trắc nghiệm`**.
2. Chọn số câu mỗi lượt (`5`, `10`, `15`, `20` hoặc `Tất cả 600`) và bấm **`Bắt đầu lượt`**.
3. Chọn đáp án (có thể bấm chuột hoặc dùng **phím tắt `1`–`4`** trên bàn phím để chọn nhanh).
   - Chế độ luyện tập sẽ báo **đúng/sai ngay lập tức** sau mỗi câu.
4. Khi có câu trả lời sai, dùng nút **`Ôn câu hay sai`** để hệ thống lọc riêng các câu cần ghi nhớ lại.

### Chế độ 2 — Thi thử tính giờ
1. Bấm **`Thi thử 20 câu · 15 phút`** (ngay trong tab Trắc nghiệm hoặc từ Dashboard).
2. Làm liên tục 20 câu trong 15 phút (hệ thống **không hiện đáp án** trong lúc đang thi).
3. Bấm nộp bài (hoặc hết giờ) để xem điểm tổng kết, rà soát lại các câu sai và kiểm tra xem có phá kỷ lục **Điểm trắc nghiệm cao nhất** trên Dashboard hay không.

---

## PHẦN 6: SỬ DỤNG `Tra cứu nhanh` & SAO LƯU TIẾN ĐỘ (2 PHÚT)

1. **Khi quên cú pháp lúc làm bài:**
   - Bấm sang tab **`Tra cứu nhanh`** để tra cứu nhóm lệnh Git/GitHub theo chủ đề mà không bị mất dữ liệu đang làm ở các tab khác.
2. **Sao lưu tiến độ cuối buổi thực hành (rất quan trọng nếu thực hành trên máy phòng lab):**
   - Quay về tab **`Dashboard`**, cuộn xuống cuối trang.
   - Bấm **`Xuất tiến độ (JSON)`** để tải tệp `.json` lưu kết quả học tập về máy/USB/Google Drive.
   - Buổi sau khi mở lại web trên máy khác, bấm **`Nhập tiến độ`** và chọn tệp `.json` vừa lưu để khôi phục toàn bộ trạng thái bài tập, điểm số và câu sai.
   - Chỉ bấm **`Đặt lại toàn bộ tiến độ`** $\rightarrow$ **`Xoá hết`** khi thực sự muốn làm lại từ đầu.

---

## TÓM TẮT KỊCH BẢN DEMO NHANH TRÊN SÂN KHẤU (NẾU TRÌNH CHIẾU WEB NÀY TRONG 3 PHÚT)

| Thời gian | Tab thao tác | Hành động trên màn hình | Câu dẫn ngắn |
|---|---|---|---|
| **0:00 – 0:30** | `Dashboard` | Chỉ tổng quan 13 nhiệm vụ, 100 bài tập, 300 lệnh, 600 câu trắc nghiệm | *"Đây là web thực hành Git & GitHub tiếng Việt với đầy đủ từ lộ trình thực chiến đến ngân hàng câu hỏi."* |
| **0:30 – 1:30** | `Lộ trình thật` | Gõ 1–2 lệnh vào terminal mô phỏng, chỉ checklist nghiệm thu | *"Web áp dụng nguyên tắc làm hai lần: tập an toàn trên terminal mô phỏng rồi mới làm thật và tick checklist."* |
| **1:30 – 2:15** | `Luyện lệnh` | Chọn 5 câu → Bắt đầu lượt → gõ 1 lệnh đúng và 1 lệnh sai | *"Phần Luyện lệnh chấm tự động bỏ qua khoảng trắng thừa, câu sai được gom vào mục Ôn câu chưa đúng."* |
| **2:15 – 3:00** | `Trắc nghiệm` & `Dashboard` | Chỉ phím tắt `1–4`, nút `Thi thử 20 câu · 15 phút` và `Xuất tiến độ (JSON)` | *"Ngoài luyện tập nhanh, người học có thể thi thử bấm giờ và xuất file JSON để nộp/lưu tiến độ."* |
