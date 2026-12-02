Bạn là người review một pull request thêm workflow dưới đây vào repo của nhóm. **Đừng chép workflow này vào repo nào.** Đọc nó, tìm lỗi, rồi đánh dấu từng mục khi xong.

```yaml
name: PR helper

on: pull_request_target

permissions: write-all

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}

      - uses: some-user/setup-tools@main

      - name: Build
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          set -x
          echo "Đang build nhánh ${{ github.head_ref }}"
          npm ci
          npm test
```

Ghi danh sách lỗi ra giấy hoặc một file trên máy, mỗi lỗi một dòng theo mẫu: **dòng nào**, **sai gì**, **kẻ xấu lợi dụng thế nào**, **sửa thế nào**. Dùng danh sách tự kiểm tra ở [mục 6 của bài "Script injection"](../../lessons/03-script-injection.md#6-danh-sách-tự-kiểm-tra-của-track) làm khung, và chạy actionlint ([bài đó, mục 5](../../lessons/03-script-injection.md#5-để-máy-bắt-giúp-actionlint)) trên bản viết lại của bạn nếu máy có Docker (không có thì bỏ qua bước này).

Muốn mentor xem danh sách của bạn? Gửi vào kênh Discord của track, hoặc nhắn riêng mentor (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../../docs/setup.md#5-hỏi-ở-đâu)).

<details>
<summary>Gợi ý nếu bị kẹt</summary>

- Workflow mẫu có **7** lỗi, mỗi lỗi ứng với ít nhất một mục trong danh sách tự kiểm tra. Có lỗi nằm ở chỗ một thứ **có mặt** mà không nên có, có lỗi nằm ở chỗ một thứ **thiếu** (hỏi: job cầm secret này đã qua luật bảo vệ nào chưa?).
- Đọc từ trên xuống: event, permissions, checkout, action thứ hai, rồi từng dòng trong `run`.
- Với mỗi dòng có `${{ }}`, hỏi: "giá trị này ai đặt?" ([bảng ở mục 4 bài "Script injection"](../../lessons/03-script-injection.md#4-dữ-liệu-nào-là-của-người-lạ)).
- Với mỗi action, hỏi: "của ai, ghim bằng gì?" ([chương 6, bài 3](../../../06-reuse/lessons/03-marketplace-safely.md)).
- Vẫn kẹt: hỏi mentor. Đọc gợi ý vẫn chưa hiểu thì nhắn mentor, đừng chỉ hỏi AI.

</details>
