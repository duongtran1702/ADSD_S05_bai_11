---
trigger: always_on
---
# Quy ước API & Dữ liệu

- Hủy lịch không xóa dòng, chỉ ghi thời điểm hủy vào `cancelled_at`.
- Trùng giờ cùng phòng, cùng ngày thì trả mã `409`.
- Không được xóa phòng đã từng có lịch.
