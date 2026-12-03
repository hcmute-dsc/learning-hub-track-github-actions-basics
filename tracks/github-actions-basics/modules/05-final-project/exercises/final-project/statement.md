Nâng repo `portfolio` của bạn thành một repo có quy trình: kiểm tra trên mỗi pull request, chặn merge khi đỏ, deploy chỉ từ `main`, tên site lấy từ biến cấu hình. Làm theo bài ["Hướng dẫn dự án cuối"](../../lessons/01-project-guide.md).

## Yêu cầu

Đủ năm bước ở [mục 2 của bài hướng dẫn](../../lessons/01-project-guide.md#2-các-bước-gợi-ý):

- **Workflow:** `check-links` chạy trên `pull_request` và `push` lên `main`; `build` và `deploy` bị bỏ qua trên PR; `deploy` qua environment `github-pages`.
- **Ruleset:** `main` bắt buộc pull request và required check `check-links`.
- **Biến cấu hình:** tên site lấy từ `vars.SITE_NAME` qua `env`, step đỏ khi biến rỗng.
- **README:** badge, link trang Pages, bảng "chạy gì, khi nào".
- **Một thay đổi thật qua PR**, có một lần `check-links` đỏ (link hỏng cố tình) rồi xanh, đã merge.

Repo phải **public** (ruleset chạy miễn phí, mentor xem được). Không có secret thật hay thông tin cá nhân của ai khác trong repo.

## Nộp bài

Dán vào ô nộp bài **link pull request** ở bước 5. Trong mô tả PR, thêm mục **Bằng chứng**:

- link trang Pages (đang hiện tên trong `SITE_NAME`);
- link lần chạy sau khi merge, có `check-links`, `build`, `deploy` xanh;
- một câu: push thẳng lên `main` báo gì.

**Không dán token hay mật khẩu** ở bất kỳ đâu. Ngại để repo public hay lỡ commit bí mật: **nhắn riêng** mentor, sẽ có cách khác.

## Tiêu chí chấm

Mentor mở repo, đọc README, xem PR và tab Actions, rồi chấm theo rubric 10 điểm:

| Tiêu chí | Điểm | Đạt khi |
| --- | --- | --- |
| Workflow | 3 | Kiểm tra trên PR và `main`, không deploy từ PR, deploy qua `github-pages` |
| Ruleset | 2 | Bắt buộc PR và required check `check-links` |
| Biến cấu hình | 2 | `vars.SITE_NAME` qua `env`, đỏ khi rỗng, repo vẫn giữ chữ giữ chỗ |
| README | 2 | Badge, link trang, bảng chạy gì khi nào |
| Quy trình | 1 | PR có đỏ rồi xanh, đã merge, trang đã cập nhật |
