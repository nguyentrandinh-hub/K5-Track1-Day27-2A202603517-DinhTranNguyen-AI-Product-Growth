# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ đối tác kích hoạt trong 30 ngày | > 60% | 30–60% | < 30% | NGÀNH: Bộ chỉ số B2B2C deck Day 27 · kiểm tra 14/12/2026 | Dưới 30% nghĩa là phần lớn nhà xe ký qua nền tảng bị "chết yểu" không có khách gọi, cần dừng mở rộng ký mới để sửa onboarding. |
| L2 | Thời gian tới cuộc gọi đầu tiên | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: Bộ chỉ số B2B2C deck Day 27 · kiểm tra 14/12/2026 | Quá 60 ngày mới có cuộc gọi thật đầu tiên thì nhà xe mất kiên nhẫn và bỏ tích hợp trước khi tạo ra doanh thu. |
| O1 | Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút | 361–420đ/phút | > 420đ/phút | TỰ TÍNH: xem phép tính O1 | Ở mức 360đ/phút mới đạt mục tiêu lãi gộp sau chia ≥ 40% của Khối 1; vượt 420đ/phút thì lãi gộp tụt xuống dưới 30%, không đủ bù vận hành. |
| O2 | Tỷ lệ tập trung vào 1 đối tác | < 40% | 40–60% | > 60% | NGÀNH: Bộ chỉ số B2B2C deck Day 27 · kiểm tra 14/12/2026 | Nếu một nhà xe chiếm trên 60% tổng lượng phút, doanh thu toàn công ty phụ thuộc vào một hợp đồng đơn lẻ và dễ sập khi họ rời đi. |
| O3 | Biến động lượng dùng theo tháng | < 20% | 20–40% | > 40% | NGÀNH: Bộ chỉ số B2B2C deck Day 27 · kiểm tra 14/12/2026 | Biến động trên 40% mỗi tháng cho thấy hành vi đặt vé chưa ổn định hoặc có đối tác lớn đột ngột tắt bot. |
| G1 | Lãi gộp sau chia đối tác | ≥ 40% | 30–39,9% | < 30% | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty ở Khối 1 là lãi gộp sau chia ≥ 40%; dưới 30% nghĩa là chi phí AI đang ăn mòn biên lợi nhuận dưới ngưỡng an toàn. |
| G2 | Doanh thu thuần sau chia | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Khối 1 chưa cho mục tiêu quy mô phút/doanh thu tuyệt đối nên cần đo 2 chu kỳ đầu làm baseline trước khi chốt ngưỡng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- Giá thu từ nhà xe (Khối 1) = 1.200đ/phút
- Chia cho nền tảng 50% (Khối 1) → Doanh thu thuần sau chia = 1.200 × 50% = 600đ/phút
- Mục tiêu lãi gộp sau chia ≥ 40% → Chi phí AI tối đa để đạt Xanh = 600 × (1 − 40%) = 600 × 0,6 = 360đ/phút
- Chi phí AI hiện tại theo Khối 1 = 380đ/phút (nằm trong vùng Vàng, tương ứng lãi gộp = (600 − 380) ÷ 600 ≈ 36,7%)
- Ngưỡng Đỏ khi lãi gộp tụt xuống dưới 30% → Chi phí AI tối đa = 600 × (1 − 30%) = 600 × 0,7 = 420đ/phút

### G1

- Doanh thu sau chia 50% = 1.200 × 50% = 600đ/phút
- Với chi phí AI Khối 1 = 380đ/phút → Lãi gộp sau chia hiện tại = (600 − 380) ÷ 600 = 220 ÷ 600 ≈ 36,7%
- Mục tiêu công ty (Khối 1): lãi gộp sau chia ≥ 40% → Xanh ≥ 40%
- Khi chi phí AI vượt 420đ/phút → Lãi gộp = (600 − 420) ÷ 600 = 180 ÷ 600 = 30% → Vàng 30–39,9%, Đỏ < 30%
