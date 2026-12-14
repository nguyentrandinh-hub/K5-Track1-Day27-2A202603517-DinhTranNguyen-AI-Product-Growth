# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại; tiền thu qua nền tảng phần mềm bán vé (đối tác giới thiệu) và chia đôi 50% doanh thu.
- Ai dùng: Hành khách gọi tới hotline để đặt vé (người dùng cuối), còn nhân viên/chủ nhà xe dùng hệ thống để nhận đơn vé và giảm tải tổng đài.
- Chạm người dùng cuối: Có. Dù bán qua nền tảng phần mềm nhà xe, chúng tôi chạm trực tiếp hành khách qua bề mặt cuộc gọi hotline (voice AI) và ghi nhận toàn bộ log đàm thoại, lịch sử đặt vé.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ các nhà xe (thu và chia 50% doanh thu qua nền tảng phần mềm bán vé), người dùng thật là hành khách gọi đặt vé của nhà xe, và chúng tôi chạm được họ trực tiếp qua cuộc gọi voice AI trên hotline.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| % đối tác đã ký có người dùng thật trong 30 ngày | Đo được hôm nay | Danh sách nhà xe đã ký trên CRM/nền tảng đối chiếu với log tổng đài có cuộc gọi hành khách trong 30 ngày. |
| Trong khách của đối tác, bao nhiêu % đã chạm sản phẩm sau 60 ngày | Chưa biết cách đo | Tử số (số hành khách gọi bot) có ở log tổng đài, nhưng mẫu số (tổng tập hành khách của nhà xe) nằm ở nền tảng/nhà xe và chưa có dữ liệu chia sẻ. |
| Ký xong bao lâu thì có người dùng cuối đầu tiên | Đo được hôm nay | Ngày ký/kích hoạt nhà xe trên CRM trừ đi thời điểm cuộc gọi hành khách đầu tiên trên log tổng đài. |
| Lượng dùng tháng này chênh tháng trước bao nhiêu | Đo được hôm nay | Tổng số phút đàm thoại tháng này so với tháng trước từ log tổng đài (cần đủ dữ liệu 2 tháng). |
| Lãi gộp sau khi chia cho đối tác | Đo được hôm nay | Khối 1: giá 1.200đ/phút, chia đối tác 50% (còn 600đ/phút), chi phí AI 380đ/phút kết hợp hóa đơn nhà cung cấp AI. |
| Một đối tác chiếm bao nhiêu % tổng lượng dùng | Đo được hôm nay | Log tổng đài nhóm theo nhà xe/đối tác: số phút của đối tác lớn nhất chia tổng số phút toàn hệ thống. |
