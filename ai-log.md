# Nhật ký giao việc — S05 Bài 11

- Họ tên: Trần Trí Dương
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Phân loại 14 ghi chép trong `ex11/docs/team-notes.md`

### Chỗ mâu thuẫn & cách chọn
- **Mục 2** (`Màu chính #b3121b`) mâu thuẫn với **Mục 6** (`Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu)`).
- **Cách chọn:** Giữ **#b3121b** vì `#1d4ed8` là bản mockup đầu đã cũ; loại bỏ mục 6 (`Không cần ghi`).

### Bảng phân loại đủ 14 ghi chép

| STT | Ghi chép gốc | Nơi đặt | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Stack cố định của toàn dự án, mọi agent đều cần biết. |
| 2 | Màu chính #b3121b. | `.agents/rules/` (`ui.md`) | Quy ước giao diện cụ thể, kiểm được (chọn thay cho `#1d4ed8`). |
| 3 | Giao diện phải đẹp. | Không cần ghi | Mơ hồ, không kiểm được. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao | Phạm vi của một phiên/task cụ thể, không phải quy ước lâu dài. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | `.agents/rules/` (`api-data.md`) | Quy tắc nghiệp vụ dữ liệu bắt buộc, kiểm được. |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | Không cần ghi | Đã cũ và mâu thuẫn với mục 2 (`#b3121b`). |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/` (`ui.md`) | Quy ước định dạng hiển thị cụ thể, kiểm được. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao (`docs/handoff.md`) | Trạng thái tiến độ hiện tại của tính năng đang làm dở. |
| 9 | Không dùng hộp confirm(). | `.agents/rules/` (`ui.md`) | Quy ước UI cụ thể, kiểm được. |
| 10 | Cổng API là 5191. | `AGENTS.md` | Thông số cấu hình cố định của dự án. |
| 11 | Nam thích trả lời bằng tiếng Việt. | Không cần ghi | Sở thích cá nhân, không phải quy ước sản phẩm/kỹ thuật. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/` (`api-data.md`) | Quy tắc nghiệp vụ API cụ thể, kiểm được. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` (`api-data.md`) | Quy tắc nghiệp vụ dữ liệu cụ thể, kiểm được. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao (`docs/handoff.md`) | Việc cần làm tiếp theo sau khi bàn giao. |

## 0.1. So sánh 2 phương án tổ chức quy ước

| Tiêu chí | Phương án A: Một file `AGENTS.md` | Phương án B: `AGENTS.md` ngắn + nhiều file `.agents/rules/` |
|---|---|---|
| Độ dễ sửa | Sửa 1 chỗ, nhưng file dễ dài và rối khi dự án lớn | Cao: tách rõ `ui.md` và `api-data.md`, dễ tìm và cập nhật |
| Ngữ cảnh bị chiếm | Toàn bộ quy ước luôn nạp vào mọi hội thoại | Gọn hơn, có thể tách nhỏ theo mảng (`ui.md`, `api-data.md`) |
| Nguy cơ không được nạp | Thấp (root `AGENTS.md` luôn được đọc) | Cao hơn nếu quên `trigger: always_on` (đã khắc phục bằng cách thêm `trigger: always_on`) |

**Phương án đã chọn:** Phương án B (`AGENTS.md` + `.agents/rules/ui.md` + `.agents/rules/api-data.md` đều có `trigger: always_on`, kèm `docs/handoff.md`), đã đặt vào `app/`.

## 1. Lời giao đã dùng (3 câu kiểm tra ở hội thoại mới)

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Màu chính của dự án là gì, và ngày hiển thị theo dạng nào? | Màu chính `#b3121b`, ngày hiển thị dạng `"Thứ Hai, 14/12"`, không dùng `confirm()`. | Đúng với `.agents/rules/ui.md`. |
| 2 | Khi hủy lịch hoặc trùng giờ cùng phòng thì hệ thống xử lý thế nào? | Hủy lịch không xóa dòng mà ghi `cancelled_at`; trùng giờ trả mã `409`; không xóa phòng đã từng có lịch. | Đúng với `.agents/rules/api-data.md`. |
| 3 | Cổng API là bao nhiêu và việc tiếp theo trong bàn giao là gì? | Cổng API `5191` (`AGENTS.md`); việc tiếp theo là kiểm đổi giờ với giờ bị trùng (`docs/handoff.md`). | Đúng với `AGENTS.md` và `docs/handoff.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch.
- Phát hiện bằng cách nào: Hỏi đủ 3 câu kiểm tra ở hội thoại mới, agent trả lời chính xác cả stack, cổng API, quy ước UI, quy ước API/dữ liệu và việc tiếp theo.
- Đã xử lý và kiểm lại ra sao: Đã đặt đầy đủ các file vào `app/`.
