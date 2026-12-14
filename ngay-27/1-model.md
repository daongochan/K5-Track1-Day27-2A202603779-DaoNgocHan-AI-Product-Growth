# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người dùng cuối tự đăng ký và bấm thanh toán gói 99.000đ/tháng trực tiếp cho Keeply (hoặc dùng gói miễn phí 3 cuộc họp/tháng), không qua doanh nghiệp hay đối tác trung gian.
- Ai dùng: Chính cá nhân người dùng đó trực tiếp mở ứng dụng Keeply để ghi âm và nhận biên bản cuộc họp hằng tuần (người trả tiền và người dùng là cùng một người).
- Chạm người dùng cuối: Không có trung gian — Keeply phân phối trực tiếp tới cá nhân qua ứng dụng mang thương hiệu Keeply, tự thu tiền và nắm trực tiếp dữ liệu hành vi sử dụng của từng tài khoản.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân người dùng trả gói 99.000đ/tháng, người dùng thật cũng chính là cá nhân đó mở app ghi biên bản họp hằng tuần, và chúng tôi chạm trực tiếp họ qua ứng dụng Keeply mà không qua bất kỳ bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt tuần đầu (Week-1 Activation Rate) | Đo được hôm nay | Bảng sự kiện (event log) của app Keeply: ghép sự kiện tạo tài khoản với sự kiện xuất xong biên bản cuộc họp thật đầu tiên trong 7 ngày đầu. |
| Tỷ lệ giữ chân theo đợt (D7 / D30 Cohort Retention) | Đo được hôm nay | Bảng sự kiện của app Keeply: theo dõi tỷ lệ người dùng theo tuần đăng ký quay lại ghi âm và tạo biên bản ở ngày 7 và ngày 30. |
| Tần suất dùng tự nhiên hằng tuần (Weekly Active Meeting Creators) | Đo được hôm nay | Bảng sự kiện của app Keeply: đếm số cuộc họp ghi âm thành công trên mỗi người dùng hoạt động hằng tuần. |
| Tỷ lệ chuyển đổi Miễn phí sang Trả tiền (Free-to-Paid Conversion) | Đo được hôm nay | Bảng tài khoản người dùng ghép với log cổng thanh toán (Stripe / App Store / Google Play) của các tài khoản từ gói free 3 cuộc họp lên gói 99.000đ/tháng. |
| Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | Đo được hôm nay | Báo cáo thuê bao từ cổng thanh toán: số người huỷ gia hạn hoặc trừ tiền thất bại không khôi phục trong tháng chia cho tổng thuê bao trả tiền đầu tháng. |
| Chi phí AI theo phân vị người dùng (Bình quân & Top 10% dùng nặng) | Chưa đo được, làm được trong 2 tuần | Khối 1 mới có mức ước tính (28.000đ/tháng trả phí, 85.000đ/tháng nhóm 10% dùng nặng, 2.500đ/tháng miễn phí) từ hoá đơn tổng; cần gắn `user_id` và `meeting_id` vào log gọi API ASR/LLM để đo tự động hằng tuần. |
| Biên lãi gộp (Gross Margin) | Đo được hôm nay | Sổ doanh thu cổng thanh toán trừ hoá đơn API nhà cung cấp mô hình AI (cả nhóm trả tiền và chi phí gánh nhóm miễn phí) cùng phí thanh toán; thông số đơn vị cơ sở nằm ở Khối 1. |
| Thời gian hoàn vốn CAC (CAC Payback Period) | Đo được hôm nay | Khối 1 và báo cáo chi phí quảng cáo Ads Manager (CAC 420.000đ/người trả tiền) chia cho lãi gộp thực tế mỗi người trả tiền mỗi tháng. |
| Tỷ lệ LTV / CAC thực tế dài hạn | Chưa biết cách đo | Sản phẩm mới chạy giai đoạn đầu nên chưa có đường cong giữ chân thực tế ở tháng 6–12 để xác định tuổi thọ khách hàng thật; phép ngoại suy từ churn tháng đầu dễ sai lệch lớn. |
| Tỷ lệ biên bản AI đạt chất lượng dùng ngay không cần sửa nặng | Chưa biết cách đo | App mới ghi nhận được hành vi mở/xuất biên bản, chưa biết cách tách biệt người dùng hài lòng không cần sửa với người dùng thấy sai nhiều nên bỏ cuộc không sửa mà không làm phiền bằng khảo sát. |
