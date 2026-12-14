# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé (Bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ đối tác kích hoạt trong 30 ngày · hiện 14,3% (2/14 nhà xe trong 30 ngày) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ đối tác kích hoạt trong 30 ngày | 2 ÷ 14 = 14,3% (tổng 60 ngày: 5/14 = 35,7%) | > 60% / 30–60% / < 30% | NGÀNH | O3 | ĐỎ |
| BÁO SỚM | L2 | Thời gian tới cuộc gọi đầu tiên | (9+21+34+58+75) ÷ 5 = 39,4 ngày | < 30 ngày / 30–60 ngày / > 60 ngày | NGÀNH | L1 | VÀNG |
| VẬN HÀNH | O1 | Chi phí AI mỗi phút đàm thoại | Chưa có hóa đơn API tháng đầu (Khối 1: 380đ/phút) | ≤ 360đ / 361–420đ / > 420đ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ tập trung vào 1 đối tác | 41.000 ÷ 66.000 = 62,1% | < 40% / 40–60% / > 60% | NGÀNH | G2 | ĐỎ |
| VẬN HÀNH | O3 | Biến động lượng dùng theo tháng | (66.000 − 38.000) ÷ 38.000 = 73,7% | < 20% / 20–40% / > 40% | NGÀNH | G2 | ĐỎ |
| KẾT QUẢ | G1 | Lãi gộp sau chia đối tác | Chưa có chi phí AI tháng đầu | ≥ 40% / 30–39,9% / < 30% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Doanh thu thuần sau chia | 66.000 × 1.200đ × 50% = 39,6 triệu đ | chưa có mốc | TỰ ĐO | | XÁM |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. Luật 1 · L1 ⏹: NẾU L1 < 30% TRONG 2 tuần liên tiếp VÀ có ≥ 5 nhà xe đủ 30 ngày THÌ dừng ký mới qua nền tảng, gọi gỡ vướng 5 nhà xe chưa kích hoạt KHÔNG THÌ không ký thêm nhà xe mới chỉ để lấy số lượng.
2. Luật 2 · L2: NẾU L2 > 60 ngày TRONG 2 đợt onboarding liên tiếp THÌ cài đặt trực tiếp cùng kỹ thuật nhà xe trong 48 giờ sau ký KHÔNG THÌ không gửi tài liệu tự cài rồi chờ.
3. Luật 3 · O1 ⏹: NẾU O1 > 420đ/phút TRONG 2 tuần liên tiếp VÀ ≥ 1.000 phút/tuần THÌ ngừng LLM/TTS đắt tiền cho câu chào/xác nhận, chuyển sang âm thanh dựng sẵn KHÔNG THÌ không giảm giá hay bù lỗ phút miễn phí.
4. Luật 4 · O2: NẾU O2 > 60% TRONG 2 tuần liên tiếp THÌ giới hạn tùy biến riêng cho nhà xe lớn nhất, dồn 70% sales chốt 3 nhà xe vừa khác KHÔNG THÌ không dồn toàn bộ kỹ thuật theo yêu cầu một nhà xe.
5. Luật 5 · G1: NẾU G1 < 30% TRONG 1 tháng chốt sổ THÌ đàm phán lại tỷ lệ chia hoặc giá giờ cao điểm cho hợp đồng mới KHÔNG THÌ không khuyến mãi hoàn tiền khi biên lãi gộp dưới ngưỡng.

- GUARDRAIL: Khi đẩy sản lượng phút (G2) và giảm chi phí AI (O1), tỷ lệ cuộc gọi chuyển sang nhân viên hoặc khách tự cúp máy không được vượt quá 15% (hiện tại trong Khối 2 đang là 31%, đã vi phạm guardrail).
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 (L1 ⏹), vì trong Khối 2 có 14 nhà xe đã ký qua 60 ngày đầu nhưng chỉ 2 nhà xe có cuộc gọi thật trong 30 ngày (14,3% < 30%), đủ cả ngưỡng, khung thời gian và cỡ mẫu ≥ 5 nhà xe.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | % cuộc gọi bot chuyển cho người (chất lượng hội thoại) | ≤ 15% | Log tổng đài 30 ngày phân loại cuộc gọi chuyển nhân viên | FIX: rút gọn kịch bản bot bớt nói dài và kiểm tra lỗi nhận diện giọng vùng miền |
| Ngày 60 | L1 · Tỷ lệ đối tác kích hoạt trong 30 ngày | ≥ 50% | Bảng CRM danh sách nhà xe ký đối chiếu log tổng đài ≥ 10 cuộc gọi thật | PIVOT: chuyển từ mô hình tự tích hợp qua nền tảng sang gói kỹ thuật đi kèm cài đặt trực tiếp |
| Ngày 90 | G1 · Lãi gộp sau chia đối tác | ≥ 40% | Báo cáo đối soát doanh thu nền tảng và hóa đơn API AI tháng thứ 3 | KILL: dừng kênh chia 50% doanh thu qua nền tảng, chuyển sang bán trực tiếp B2B |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (ngày 90) tỷ lệ kích hoạt L1 vẫn dưới 30% hoặc lãi gộp sau chia G1 dưới 30% dù đã FIX onboarding và rút gọn hội thoại, dừng kênh phân phối chia 50% qua nền tảng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O1 · Chi phí AI mỗi phút đàm thoại | Xuất hóa đơn chi tiết STT, LLM, TTS và tổng đài tháng vừa rồi chia cho 66.000 phút | 21/12/2026 |
| G1 · Lãi gộp sau chia đối tác | Tổng hợp hóa đơn API AI tháng đầu để trừ khỏi doanh thu sau chia 39,6 triệu đ | 21/12/2026 |
| G2 · Doanh thu thuần sau chia | Đo đủ 2 chu kỳ tháng đầu (tháng 12/2026 và 01/2027) để chốt ngưỡng baseline | 14/02/2027 |
