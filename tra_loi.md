# Bài N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### 1.1. Trước khi sửa

Chạy `npm test` trong `starter/todo-app` (khi `package.json` đang cấu hình `"test": "node --test test/*.spec.js"`):

```text
> test
> node --test test/*.spec.js

TAP version 13
1..0
# tests 0
# suites 0
# pass 0
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 8.5769
```

- Tóm tắt: `# tests 0`, `# pass 0`, `# fail 0` (exit code `0`).
- Nguyên nhân: ba tệp test trong `test/` đều có đuôi `.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`), không tệp nào khớp mẫu `test/*.spec.js` nên Node không chạy test nào.

### 1.2. Sau lần sửa 1 — sửa `package.json`

Sửa `scripts.test` trong `package.json` từ `"node --test test/*.spec.js"` thành `"node --test test/*.test.js"`, sau đó chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
not ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  error: "Cannot read properties of undefined (reading 'getFullYear')"
  name: 'TypeError'
  stack: |-
    todayLocal (src/filters.js:2:17)
    overdue (src/filters.js:8:17)
    renderTitle (src/render.js:3:13)
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 3
# fail 1
# cancelled 0
# skipped 0
# todo 0
```

- Tóm tắt: `# tests 4`, `# pass 3`, `# fail 1` (exit code `1`).
- Nguyên nhân lỗi ở test 3: hàm `renderTitle(tasks, now)` trong `src/render.js` gọi `overdue(tasks)` mà thiếu tham số `now`, khiến `todayLocal(undefined)` ném ra `TypeError`.

### 1.3. Sau lần sửa 2 — sửa `src/render.js`

Sửa dòng 3 trong `src/render.js` từ `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`, sau đó chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 4
# fail 0
# cancelled 0
# skipped 0
# todo 0
```

- Tóm tắt: `# tests 4`, `# pass 4`, `# fail 0` (exit code `0`).
- Kiểm tra bằng `node kiem_tra.js` trong thư mục `N2`: đạt `7/7` mục.

| Lúc | `npm test` |
|---|---|
| Trước khi sửa | `# tests 0`, `# pass 0`, `# fail 0` |
| Sau lần sửa 1 (`package.json`) | `# tests 4`, `# pass 3`, `# fail 1` |
| Sau lần sửa 2 (`src/render.js`) | `# tests 4`, `# pass 4`, `# fail 0` |

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- **Đúng về mặt câu chữ:** Khi chạy `npm test`, Node trả về `# fail 0` và kết thúc với mã thoát `0`, nên nhận xét "không có test nào lỗi" không sai sự thật.
- **Không đủ để nhận (nghiệm thu):** Lý do không có test nào lỗi là vì `# tests 0` — **không có một test nào thực sự được chạy** (do mẫu `test/*.spec.js` trong `package.json` không khớp với các tệp `test/*.test.js`). Khi 0 test chạy thì hiển nhiên 0 test lỗi, nên kết quả đó không hề kiểm chứng được chức năng mà agent vừa viết. Thực tế `src/render.js` vẫn còn lỗi thiếu tham số `now` khi gọi `overdue(tasks, now)`, nếu gửi cho chị Linh thì chương trình sẽ văng `TypeError`.
- **Nguyên tắc kiểm tra trong vòng lặp agent (Lesson 02):** Ở chặng kiểm tra, luôn phải đọc **số test đã chạy (`# tests`)** và **số test qua (`# pass`)** trước khi nhìn số lỗi (`# fail`), đồng thời đối chiếu với số test dự án thực sự có (3 tệp, 4 test). Chỉ chấp nhận kết quả khi đủ số test dự kiến đều đã chạy và đều qua (`# tests 4`, `# pass 4`, `# fail 0`).
