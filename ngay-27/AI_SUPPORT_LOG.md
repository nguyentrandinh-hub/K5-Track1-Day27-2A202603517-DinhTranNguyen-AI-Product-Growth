# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn đề C, chốt mô hình B2B2C và phân loại 6 chỉ số từ slide deck Day 27 | Bạn làm chính, AI soi lại | Tự đối chiếu thực tế dòng tiền 1.200đ/phút chia 50% và bề mặt hotline; giữ nguyên đánh giá "Chưa biết cách đo" cho chỉ số % khách của đối tác chạm sản phẩm sau 60 ngày |
| Chọn 7 chỉ số và viết định nghĩa cột `not_counted`, `predicts` ở Trạm 2 | Bạn quyết định bộ chỉ số, AI rà soát định nghĩa | Cắt gọn còn 7 chỉ số (2 báo sớm, 3 vận hành, 2 kết quả), loại bỏ các chỉ số khó thu thập và tự kiểm tra đủ 11 cột CSV UTF-8 |
| Suy ngược ngưỡng TỰ TÍNH (`O1`, `G1`) và lấy ngưỡng NGÀNH từ slide ở Trạm 3 | Bạn tính và chốt ngưỡng, AI kiểm tra chéo | Tự bấm máy tính kiểm tra lại: `1.200đ × 50% = 600đ/phút`, lãi gộp ≥ 40% → chi phí AI tối đa `360đ/phút`; để `G2` là TỰ ĐO thay vì bịa mốc |
| Viết 5 luật xử lý, 2 luật ngừng ⏹ và Guardrail ở Trạm 4 | Bạn viết khung luật, AI red-team | Soát lại từng luật đảm bảo không dùng từ "xem xét", vế KHÔNG THÌ chặn đúng phản xạ ký thêm nhà xe ồ ạt, và bổ sung ngưỡng Guardrail 15% |
| Commit ngưỡng, mở Khối 2 tô màu dashboard và đặt 3 cổng 90 ngày ở Trạm 5 | Bạn thực hiện commit, tính số và chốt quyết định; AI hỗ trợ tổng hợp | Tự kiểm tra phép tính Khối 2 (`2/14 = 14,3%`, trung bình `39,4 ngày`, tập trung `62,1%`), sửa lỗi hiển thị bảng O3 và chạy `kiem_nop_bai.py` đạt 0 lỗi |
