## Khi review bài này

1. **README như người lạ:** có badge, link trang, bảng ở bước 4 của bài hướng dẫn. Badge đỏ hoặc trỏ workflow khác thì trừ ở tiêu chí README.
2. **Workflow:** mở `.github/workflows/pages.yml`. Trên trang PR, `build` và `deploy` phải hiện **skipped**. Có `deploy` chạy từ PR là trừ hết điểm Workflow.
3. **Ruleset:** Settings của repo không xem được nếu bạn không có quyền; thay vào đó xem trên PR: dòng "Required" cạnh check `check-links`, và câu trả lời về push thẳng trong mục Bằng chứng.
4. **Biến cấu hình:** `index.html` trong repo còn `__SITE_NAME__`; trang Pages hiện tên thật. Step chèn tên đọc qua `env` và `$SITE_NAME`, không có `${{ vars.SITE_NAME }}` nằm thẳng trong `run`.
5. **Quy trình:** lịch sử check của PR có một lần đỏ (link hỏng) rồi xanh.

## Lỗi hay gặp

- Required check chưa thêm vì "không tìm thấy check": nhắc mở PR trước để check chạy một lần.
- Step chèn tên đứng sau `upload-pages-artifact`: trang vẫn ghi `__SITE_NAME__`.
- Tạo `SITE_NAME` ở tab Secrets: vẫn chạy được trên log (giá trị bị che), nhưng sai chỗ; góp ý chuyển sang Variables vì tên site không phải bí mật.

## Góp ý nên tránh

- Đòi matrix, cache, reusable workflow hay ghim SHA: thuộc track GitHub Actions trung cấp.
- Chấm thiết kế giao diện portfolio.

## Khi nhận xét

Nêu ít nhất một điểm làm tốt và một điểm nên sửa, gắn với tiêu chí cụ thể. Bài chưa đạt: ghi rõ tiêu chí nào và cách kiểm tra lại.
