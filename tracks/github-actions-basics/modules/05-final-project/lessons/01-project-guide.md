---
uid: 01a239c0-5cfc-709e-901e-6246dfb8e4b9
slug: project-guide
title: "Hướng dẫn dự án cuối: portfolio có quy trình"
estimatedMinutes: 15
objectives:
  - "Ráp chương 1–4 thành một quy trình cho repo portfolio: kiểm tra trên PR, chặn merge khi đỏ, deploy từ main"
  - "Đổi nội dung trang bằng biến cấu hình mà không sửa code"
  - "Tự kiểm tra repo và nộp bài bằng pull request"
prerequisites:
  - github-actions-basics/variables-secrets/environments
authors: [github:TienNHM]
terms: [pipeline]
---

# Hướng dẫn dự án cuối: portfolio có quy trình

Bạn đã có repo `portfolio` từ [chương 2](../../02-deploy-pages/lessons/01-pages-workflow.md). Dự án cuối không làm repo mới: bạn nâng nó thành một repo có **pipeline** (*đường ống*: chuỗi bước tự động nối nhau, từ lúc có thay đổi tới lúc thay đổi lên mạng), giống cách một nhóm nhỏ làm việc thật. Mất khoảng **2 giờ**.

## 1. Trước và sau

| | Sau chương 2 | Sau dự án cuối | Học ở |
| --- | --- | --- | --- |
| Kiểm tra link | Chạy trên PR và khi push | Như cũ, và là **required check**: đỏ thì không merge được | [chương 2](../../02-deploy-pages/lessons/02-link-check.md), [3](../../03-ci-tests/lessons/03-status-checks.md) |
| Đổi `main` | Push thẳng được | Chỉ qua pull request | [chương 3](../../03-ci-tests/lessons/03-status-checks.md#3-bật-ruleset-từng-bước) |
| Tên site | Viết cứng trong `index.html` | Lấy từ biến cấu hình `SITE_NAME` lúc build | [chương 4](../../04-variables-secrets/lessons/01-env-and-vars.md#4-biến-cấu-hình-vars-giá-trị-nằm-ngoài-file-workflow) |
| Deploy | Từ `main` | Từ `main`, qua environment `github-pages` | [chương 2](../../02-deploy-pages/lessons/01-pages-workflow.md), [4](../../04-variables-secrets/lessons/03-environments.md) |
| README | Có hoặc không | Có badge và bảng "chạy gì, khi nào" | [chương 3](../../03-ci-tests/lessons/03-status-checks.md#5-badge-trên-readme) |

```mermaid
flowchart LR
  PR["pull request"] --> C["check-links"]
  C -->|"đỏ"| F["sửa, push lại"] --> C
  C -->|"xanh"| M["merge vào main"]
  M --> C2["check-links"] --> B["build: chèn SITE_NAME"] --> D["deploy: github-pages"]
```

## 2. Các bước gợi ý

Commit sau **mỗi** bước. Từ bước 2 trở đi, mọi thay đổi vào `main` đi qua pull request.

**Bước 1. Workflow.** Mở `.github/workflows/pages.yml`. Nó phải giống bài ["Kiểm tra link trước khi deploy"](../../02-deploy-pages/lessons/02-link-check.md#3-workflow-hoàn-chỉnh): `check-links` chạy trên cả `pull_request` lẫn `push`, `build` và `deploy` bị bỏ qua trên PR. Chưa giống thì sửa cho giống.

**Bước 2. Ruleset.** Bật ruleset cho `main` như [chương 3](../../03-ci-tests/lessons/03-status-checks.md#3-bật-ruleset-từng-bước): bắt buộc pull request, và **Require status checks to pass** với check `check-links`. Thử push thẳng lên `main`: phải bị từ chối (`GH013`).

**Bước 3. Tên site từ biến cấu hình.** Trong `index.html`, thay tên của bạn ở tiêu đề bằng chữ giữ chỗ `__SITE_NAME__`. Tạo biến `SITE_NAME` (Settings → **Secrets and variables** → **Actions** → **Variables**) với giá trị là tên bạn muốn hiện. Trong job `build`, thêm một step **trước** step đóng gói:

```yaml
      - name: Chèn tên site
        env:
          SITE_NAME: ${{ vars.SITE_NAME }}
        run: |
          test -n "$SITE_NAME" || { echo "Chưa tạo biến SITE_NAME"; exit 1; }
          sed -i "s|__SITE_NAME__|$SITE_NAME|g" index.html
```

**Đọc hiểu:**

- `env` + `vars`: đúng cách đọc biến ở [chương 4](../../04-variables-secrets/lessons/01-env-and-vars.md#3-hai-cách-đọc-biến-ten-và--envten-). `run` đọc `$SITE_NAME`, không chèn `${{ }}` thẳng vào lệnh.
- `test -n "$SITE_NAME"`: kiểm tra biến **không rỗng**. Rỗng thì in lời nhắc và `exit 1` cho step đỏ, thay vì deploy một trang ghi `__SITE_NAME__` (biến chưa tạo thì `vars` ra chuỗi rỗng, không báo lỗi).
- `sed -i "s|A|B|g" file`: tìm chữ `A`, thay bằng `B`, ở mọi chỗ (`g`), ghi thẳng vào file (`-i`). Dùng `|` làm dấu ngăn nên giá trị có dấu `/` cũng không sao; chỉ đừng đặt dấu `|` trong tên site.
- Chỉ job `build` đổi file, và chỉ trên runner: `index.html` trong repo vẫn giữ `__SITE_NAME__`. Muốn đổi tên site thì sửa biến trong Settings rồi bấm **Run workflow**, không cần commit.

**Bước 4. README.** Thêm badge của workflow ([chương 3, mục 5](../../03-ci-tests/lessons/03-status-checks.md#5-badge-trên-readme)), link trang Pages, và một bảng ngắn:

| Khi nào | Chạy gì |
| --- | --- |
| Mở hoặc cập nhật pull request | `check-links` |
| Merge vào `main` | `check-links`, rồi `build` (chèn `SITE_NAME`), rồi `deploy` |
| Đổi tên site | Sửa biến `SITE_NAME`, rồi **Run workflow** |

**Bước 5. Một thay đổi thật qua PR.** Thêm một mục mới vào portfolio (một dự án, một kỹ năng), mở PR. Cố tình thêm một link hỏng trước, để thấy `check-links` đỏ và nút merge bị khóa; sửa, push lại, thấy xanh rồi merge. Đây là PR bạn nộp.

## 3. Tự kiểm tra trước khi nộp

- [ ] Push thẳng lên `main` bị từ chối.
- [ ] PR có link hỏng: `check-links` đỏ, không merge được. Sửa xong thì xanh.
- [ ] Sau khi merge: tab **Actions** có lần chạy với `check-links`, `build`, `deploy` đều xanh; trang Pages hiện tên trong `SITE_NAME`.
- [ ] Đổi giá trị `SITE_NAME`, **Run workflow**: trang đổi tên mà không có commit mới.
- [ ] README có badge, link trang và bảng ở bước 4.
- [ ] Không có token hay mật khẩu nào trong repo hoặc trong log.

## 4. Ngoài thực tế

Đây là quy trình tối thiểu của hầu hết repo trong một nhóm: không ai push thẳng lên nhánh chính, máy kiểm tra mọi PR, chỉ code đã merge mới lên mạng, và cấu hình (tên site, địa chỉ API) nằm ngoài code. Track [GitHub Actions trung cấp](https://learn.hcmute-dsc.io.vn/tracks/github-actions-intermediate) đi tiếp: chạy nhanh hơn bằng cache, dùng lại workflow, và giữ workflow an toàn.

## 5. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Không tìm thấy `check-links` khi thêm required check | Check chỉ hiện sau khi nó chạy ít nhất một lần: mở một PR trước, rồi quay lại thêm |
| Step "Chèn tên site" đỏ với `Chưa tạo biến SITE_NAME` | Biến nằm ở tab **Variables** (không phải Secrets), tên đúng từng chữ hoa |
| Trang vẫn hiện `__SITE_NAME__` | Step chèn tên đứng **sau** step đóng gói, hoặc chữ giữ chỗ trong `index.html` gõ khác |
| `deploy` chờ mãi | Environment `github-pages` có luật bảo vệ khác mặc định: xem [chương 4](../../04-variables-secrets/lessons/03-environments.md#7-khi-bị-lỗi) |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#5-hỏi-ở-đâu)), kèm link lần chạy |

## Tóm tắt

- Dự án cuối = repo `portfolio` của bạn, thêm ruleset, required check, biến cấu hình và README.
- Mọi thay đổi vào `main` đi qua PR; đỏ thì không merge được.
- Nộp link PR ở bước 5, mentor chấm theo rubric trong [bài tập dự án](../exercises/final-project/statement.md).
