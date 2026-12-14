# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 30%
- TRONG: 2 tuần liên tiếp
- VÀ: có ít nhất 5 nhà xe đã ký đủ 30 ngày trong mẫu
- THÌ: Dừng chạy chiến dịch ký mới qua nền tảng, cử 1 người gọi trực tiếp cho 5 nhà xe chưa kích hoạt để gỡ vướng cài đặt hotline trong tuần này
- KHÔNG THÌ: Không ký thêm nhà xe mới qua đối tác nền tảng chỉ để lấy số lượng hợp đồng

## Luật 2 · L2
- NẾU: L2 > 60 ngày
- TRONG: 2 đợt onboarding liên tiếp
- THÌ: Rút gọn quy trình tích hợp xuống còn 1 buổi cài đặt trực tiếp cùng kỹ thuật nhà xe trong 48 giờ sau khi ký
- KHÔNG THÌ: Không gửi tài liệu hướng dẫn tự cài đặt rồi chờ nhà xe tự làm

## Luật 3 · O1 ⏹
- NẾU: O1 > 420đ/phút
- TRONG: 2 tuần liên tiếp
- VÀ: tổng lưu lượng từ 1.000 phút/tuần trở lên
- THÌ: Ngừng dùng mô hình LLM/TTS đắt tiền cho câu chào và xác nhận đơn giản, chuyển sang file âm thanh dựng sẵn hoặc model nhẹ hơn
- KHÔNG THÌ: Không giảm giá cho nhà xe hay bù lỗ bằng cách tăng giới hạn phút miễn phí

## Luật 4 · O2
- NẾU: O2 > 60%
- TRONG: 2 tuần liên tiếp
- THÌ: Giới hạn việc làm tính năng riêng cho nhà xe lớn nhất và chuyển 70% thời gian sales sang chốt 3 nhà xe quy mô vừa khác
- KHÔNG THÌ: Không tiếp tục dồn toàn bộ nguồn lực kỹ thuật để tùy biến riêng theo yêu cầu của một nhà xe duy nhất

## Luật 5 · G1
- NẾU: G1 < 30%
- TRONG: 1 tháng chốt sổ
- THÌ: Đàm phán lại tỷ lệ chia doanh thu hoặc áp dụng giá giờ cao điểm với nền tảng cho các hợp đồng ký mới từ tháng sau
- KHÔNG THÌ: Không chạy khuyến mãi hoàn tiền hay mở rộng quảng cáo khi biên lãi gộp đang dưới ngưỡng an toàn

## Guardrail

- Khi đẩy sản lượng phút đàm thoại (G2) và giảm chi phí AI mỗi phút (O1) xuống, tỷ lệ cuộc gọi phải chuyển sang nhân viên nhà xe hoặc khách tự cúp máy giữa chừng không được vượt quá 15%; nếu vượt 15% thì thay đổi đó không tính là thắng và phải hoàn nguyên.
